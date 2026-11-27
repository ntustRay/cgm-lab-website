# Working on the CGM Lab website

- Routes live under `src/app/` and shared components under `src/components/`. Update the matching JSON in `public/data/` for changes to lab news, publications, schedules, or other site content.
- Use `npm ci` and `npm run dev` for local work. Check the edited pages at the configured base path and run `npx next build` to verify the static export.
- Keep the static export and the `/cgm-lab-website` subpath configured in `next.config.ts` in mind when changing links or assets.
