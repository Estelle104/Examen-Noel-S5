# AGENTS — Views (PHP)

Read root [AGENTS.md](../../AGENTS.md) first. Security: [SECURITY.md](../../SECURITY.md).

## Purpose

HTML (and fragments) only. Native PHP templates under `app/views/`.

## Nuances (easy to get wrong)

1. **Engine:** Flight's native view engine is configured in `bootstrap.php` with `.php`. Controllers call `$app->render('name', $data)`.
2. **Layout:** buffer page content and require `layout.php` for full pages.

   ```twig
   <?php $title = '…'; ob_start(); ?>…<?php $content = ob_get_clean(); require __DIR__ . '/layout.php'; ?>
   ```

3. **Globals available:** `csp_nonce`, `app_env`, `base_url` (from services). Prefer these over hardcoding hosts.
4. **Escaping:** PHP does not escape automatically. Use `htmlspecialchars()` (or the `e()` helper in `layout.php`) for output, especially user content.
5. **No business logic:** no DB calls, no `$_ENV`, no Flight facades in templates. Pass data from the controller.
6. **Links:** `<?= e($base_url) ?>posts` — `Config::baseUrl()` is normalized with a trailing slash.
7. **CSP:** if you add inline `<script>` or `<style>`, attach `nonce="{{ csp_nonce }}"` and keep `SecurityHeadersMiddleware` in mind.
8. **Partials:** use `require` with explicit paths; keep names clear (`posts/_row.php`).
10. **JSON APIs** do not use Twig — controllers return `$app->json(...)`.

## Do not

- Add Twig, Latte, Blade, or another template engine as a second system.
- Put secrets or env dumps in templates for “debugging” on shared environments.
- Disable autoescape globally.
