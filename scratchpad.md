# Scratchpad

Random notes for sandbox experiments.

## API Design Thoughts

- Prefer JSON:API for consistency across services.
- Use `dry-validation` for request params in Rails.
- Versioning via `Accept` header, not URL path.
- Always return structured errors: `{ errors: [{ code, detail }] }`.

## Ruby Bits

- `Array#sum` is handy, but remember `nil + 1` raises.
- Consider `filter_map` instead of `map` + `compact`.

## TODO

- [ ] Try out `hanami-api`.
- [ ] Compare `sequel` vs `activerecord` for a small tool.
