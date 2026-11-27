# Sibling library: x-widgets-antdv

`x-widgets-antdv` is the sibling library of the same widget family, targeting **Ant Design Vue 4**. Like this package (`x-widgets-element-plus`, targeting Element Plus 2), it shares the same schema-first API design: declare a field once and let the components bridge it into forms and tables.

The two packages target different UI frameworks and are built and published independently.

## Which to choose

- Your project already uses **Element Plus** → choose this package, `x-widgets-element-plus`.
- Your project already uses **Ant Design Vue** → choose the sibling, `x-widgets-antdv`.
- Mixing both frameworks' plugins and styles in one screen does not give API parity and causes conflicts; do not do it.

## Names and behavior are not interchangeable

The concepts are shared, but component names, schema field support, table and slot conventions follow each framework's native contract. For example, this package exports `Autocomplete` while the Ant Design Vue package spells it `AutoComplete`; tables use `data`/`TableColumn` here versus `dataSource`/columns there. When migrating, check every export and type against the target package, and do not silently map unsupported props. See [cross-library compatibility](/en/components/compatibility).

## Install the sibling

```sh
npm install x-widgets-antdv vue ant-design-vue @ant-design/icons-vue vue-router
```

## Sibling documentation

- Docs site: https://michael-py001.github.io/x-widgets-antdv/
