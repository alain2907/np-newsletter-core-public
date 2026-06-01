# np-newsletter-core-public

Mirror public servant les release zips pour le plugin `np-newsletter-core` (réseau Fleet Manager, newsletter Brevo mutualisée).

**Ne pas push de code ici.** Source = repo privé `alain2907/np-newsletter-core`.

## Endpoint releases

- Latest zip : https://github.com/alain2907/np-newsletter-core-public/releases/latest/download/np-newsletter-core.zip
- Releases historiques : https://github.com/alain2907/np-newsletter-core-public/releases

## Notes

- PUC (plugin-update-checker) **non embarqué** en v0.2.x. Pas de manifest.json runtime nécessaire. Mirror sert juste les zips pour `wp plugin install --force` côté CFC.
- Si PUC ajouté plus tard (v0.3.x ?), pattern manifest.json LIVE identique à np-affiliation-core-public sera ajouté ici.

## Workflow release

1. Tag v0.X.Y sur le repo source privé `alain2907/np-newsletter-core`.
2. Build zip : `git clone --branch v0.X.Y` + `zip -r np-newsletter-core.zip np-newsletter-core/`.
3. `gh release create v0.X.Y np-newsletter-core.zip --repo alain2907/np-newsletter-core-public`.

Pas de wiki, pas de Pages — juste releases.
