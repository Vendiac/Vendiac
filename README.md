<p align="center"><img src="https://vendiac.github.io/solid/assets/solid-logo-blue.png" alt="Vendiac Solid" width="110" height="110"></p>

# Vendiac

Vendiac builds online store software. **Vendiac Solid** is Vendiac's TypeScript templating language for online store themes, created by VENDIAC COMPANY LIMITED.

## Vendiac Solid

A `.solid` file is plain HTML plus `{{ }}` output, filters and attribute directives such as `v-if`, `v-for` and `v-let`. Solid 1.0 implements 189 commerce objects and 250 filters, and its compiler checks every file before it renders. It is open source under the MIT License and runs without a Vendiac account or store.

```html
<h2>{{ section.settings.heading }}</h2>
<p v-for="item in collection.products">{{ item.title }}: {{ item.price | money }}</p>
```

- Source code: [github.com/Vendiac/solid](https://github.com/Vendiac/solid)
- Documentation and live playground: [vendiac.github.io/solid](https://vendiac.github.io/solid/)
- Release: [Vendiac Solid 1.0](https://github.com/Vendiac/solid/releases/tag/v1.0)

## Learn and build

- [Vendiac Study](https://vendiac.study/): learn Vendiac Solid with guided lessons.
- [Vendiac Dev](https://vendiac.dev/): Vendiac developer documentation.
- [Vendiac](https://vendiac.com/): build an online store with Vendiac.

## Community

- [Vendiac Discord](https://discord.com/invite/vendiac)
- Email: [support@vendiac.com](mailto:support@vendiac.com)
