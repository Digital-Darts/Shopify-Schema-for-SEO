# Shopify Schema for SEO

A Liquid snippet that adds breadcrumbs to a Shopify store, as a visible trail
for shoppers and as `BreadcrumbList` structured data for Google.

Both come out of the same snippet and are built from the same values, so they
cannot drift apart. That matters. Google can drop a rich result when the
structured data describes something the page does not show.

## What it renders

On a collection page:

    Home > Collections > Winter Jackets

On a product page, when the shopper arrived through a collection:

    Home > Winter Jackets > Alpine Parka

Alongside the visible trail it emits JSON-LD:

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com" },
    { "@type": "ListItem", "position": 2, "name": "Winter Jackets", "item": "https://example.com/collections/winter-jackets" },
    { "@type": "ListItem", "position": 3, "name": "Alpine Parka", "item": "https://example.com/products/alpine-parka" }
  ]
}
```

## Install

1. Copy [`Breadcrumbs`](Breadcrumbs) into your theme as
   `snippets/breadcrumbs.liquid`.
2. Render it in `templates/product.liquid` and `templates/collection.liquid`,
   or in the equivalent sections on an Online Store 2.0 theme. Put it above the
   page title.

   ```liquid
   {% render 'breadcrumbs' %}
   ```

3. Style `.breadcrumbs` to suit the theme. The snippet ships no CSS.

## Getting the collection into product breadcrumbs

Shopify only knows which collection a shopper came through if the link said so.
In your collection grid, link to products like this:

```liquid
<a href="{{ product.url | within: collection }}">{{ product.title }}</a>
```

Without `within`, product breadcrumbs fall back to `Home > Product`. That is
still valid structured data, just a shorter trail.

## Translating the labels

The labels are plain strings at the top of the snippet so it works on any theme
without assuming locale keys exist. To translate them, swap in your own:

```liquid
{%- assign home_label = 'general.breadcrumbs.home' | t -%}
```

## Checking it worked

Paste a product URL into Google's
[Rich Results Test](https://search.google.com/test/rich-results). It should
report a valid Breadcrumbs item with the same steps you can see on the page.

## Notes on the rewrite

This snippet previously used microdata (`itemscope` and `itemprop`) against
`http://schema.org`. Google still parses microdata, but JSON-LD is the format
it recommends, and the `http` schema.org reference was outdated. The visible
trail was kept and the markup moved to JSON-LD.

## Licence

Use it, change it, ship it. No attribution needed.

Built by [Digital Darts](https://www.digitaldarts.com.au), a Shopify SEO and
Google Ads agency in Australia.
