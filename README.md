# World Unlocked

Technical preview (not public account-based alpha). Zero paid services enabled. Mobile-first static site with MapLibre, OpenFreeMap, foreground GPS (explicit permission), approximate 10 m radius grid, deduplicated area, local history, data export/delete, dark/light settings and DE/EN. No fake accounts or rankings. No GPS data sent to a project backend. External map requests reveal requested map regions to the map provider.

## Deployment
Repository Settings > Pages > Build and deployment > Deploy from a branch > main / (root). Use HTTPS. No build required. GitHub Pages source must be enabled by owner if not already configured.

## Known limitations
Local preview does not satisfy account requirement for final alpha; it is explicitly labeled. LocalStorage has limited capacity, no cross-device sync. GPS only while visible and permitted; not reliable in closed browser. Grid is approximately 5 m cells counted by centre within 10 m, no exact polygon union. Position near poles beyond 85 degrees unsupported. Interpolation bounded to 20 seconds/3 km; distance is approximate. Green overlay is not a true global fog mask. No satellite tiles, region statistics, address search, downloaded offline maps or full locale coverage. No server anti-cheat. No login, social features, admin dashboard or push notifications until dedicated backend is provisioned. Do not use a shared unrelated project without authorization. The app shell is cached, not third-party maps.

## Tests
Core checks run on initial development: first circle, duplicate fix, poor accuracy, jump rejection, movement, antimeridian distance. Browser/device, installability and live deployment require further tests.

## Next
Dedicated free Supabase project or organization, RLS policies, authenticated GPS ingestion and server deduplication, private profile/friends and aggregate rankings, quota monitoring, privacy review, end-to-end tests. No secrets in public code. No paid plan without approval.

## Auth and GPS update
The previously empty Supabase project is now the authentication backend (publishable key only). Email/password signup, sign-in, sign-out and recovery are wired to Supabase Auth. Hosted default SMTP limits email recipients to organization members; public email delivery and redirect settings still need configuration. No end-to-end account creation or actual device GPS test performed. New local exploration storage is scoped to account ID; prior preview progress is preserved separately, not automatically assigned. Fresh GPS fixes up to 10 m reported accuracy unlock cells; imprecise fixes display in amber with a blue accuracy circle, stale/duplicate fixes do not unlock. Auth is required for exploration. Cloud sync is not yet enabled.
