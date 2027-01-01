# RASTA RACING

Hub oficial de Rasta Racing: setups de Le Mans Ultimate, campeonato, reviews y sorteos.
Web estática en un solo `index.html` (Tailwind + Supabase JS por CDN).

## Supabase: qué pasó y cómo no repetirlo

La web usa Supabase para el hub de setups: tabla `setups` (leer, publicar y votar)
y bucket de Storage `setups_lmu` (archivos .json/.svm). En el cliente solo va la
clave **publishable/anon**, que es pública por diseño; la seguridad real la dan
las políticas RLS del proyecto. Nunca pongas la clave `service_role` en este repo.

**La pausa:** en el plan gratuito, Supabase pausa el proyecto tras ~1 semana sin
actividad. No se borra nada: al reactivarlo desde el panel («Coming up…») tarda
unos minutos y la web vuelve a funcionar tal cual. Reactivar es lo correcto.

**Para que no vuelva a dormirse** hay un workflow
`.github/workflows/supabase-keepalive.yml` que hace una lectura ligera cada
3 días. Para activarlo crea dos secrets en
*Settings → Secrets and variables → Actions*:

- `SUPABASE_URL` — la URL del proyecto.
- `SUPABASE_ANON_KEY` — la clave publishable/anon (la misma de la web).

Y lánzalo una vez a mano desde la pestaña *Actions* para comprobar que responde
200. Ojo: en repos públicos GitHub desactiva los workflows programados tras
60 días sin actividad en el repo; un commit ocasional lo evita. La alternativa
sin trucos es el plan Pro de Supabase, que no pausa proyectos.

**Si aun así se duerme**, la web ya no se rompe: la sección de setups reintenta,
muestra la última copia guardada en el navegador y avisa de que la base de
datos está despertando.

## Seguridad recomendada (RLS)

Revisa en el panel de Supabase que las políticas sean mínimas. Sugerencia:

```sql
-- Lectura pública de setups
create policy "setups lectura publica" on public.setups
  for select to anon using (true);

-- Publicar setups (sin login): solo insertar, con votos a 0
create policy "setups insertar" on public.setups
  for insert to anon with check (votos = 0);

-- Votar: ojo, un UPDATE abierto permite cambiar cualquier columna.
-- Mejor una función RPC que solo sume 1 voto:
create or replace function public.votar_setup(setup_id bigint)
returns void language sql security definer as $$
  update public.setups set votos = votos + 1 where id = setup_id;
$$;
-- y quitar la política de UPDATE directo para anon.
```

En Storage, bucket `setups_lmu`: lectura pública e inserción para anon solo si
quieres subidas sin login; limita tipos/tamaño en la configuración del bucket.
