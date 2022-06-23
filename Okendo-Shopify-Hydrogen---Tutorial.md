***

ℹ️ This tutorial uses the default Shopify Hydrogen app. Click [here](https://shopify.dev/custom-storefronts/hydrogen/getting-started/create) to learn how to create the default Hydrogen app.

***


## What you’ll achieve

At the conclusion of this tutorial, you’ll accomplish the following:

- The Reviews Widget and Star Ratings appear on the product page
- The Reviews Widget appears on the homepage of your store showing reviews for all products

### Requirements

- You must use the Shopify Hydrogen [demo app](https://shopify.dev/custom-storefronts/hydrogen/getting-started/create)
- You have [installed Okendo Shopify Hydrogen](https://www.npmjs.com/package/@okendo/shopify-hydrogen)

***

💡 Currently, Okendo widgets are server components only. If you want to use them within a client component, you must pass the widget 
components as props to your client component. Widget components can be used directly in a server component.

[Learn More About Component Architecture Here](https://shopify.dev/api/hydrogen/components#customizing-hydrogen-components)

***

## Step 1: Add Reviews Widget and Star Ratings to a product page

1. Open **products/[handle].server.tsx** and import `OkendoReviewsWidget` and `OkendoStarRating`.
2. Add `<OkendoStarRating productId={product.id} />` and `<OkendoReviewsWidget productId={product.id} />` (highlighted below) where you would like the Star Rating and Reviews Widget to appear on your product page.
    
    ```tsx
    /* products/[handle].server.tsx */
    **import { OkendoReviewsWidget, OkendoStarRating } from '@okendo/shopify-hydrogen';**
    
    export default function Product() {

      ...

      return (
        <Layout>
          <Suspense>
            <Seo type="product" data={product} />
          </Suspense>
          <ProductOptionsProvider data={product}>
            <Section padding="x" className="px-0">
              <div className="grid items-start md:gap-6 lg:gap-20 md:grid-cols-2 lg:grid-cols-3">
                <ProductGallery
                  media={media.nodes}
                  className="w-screen md:w-full lg:col-span-2"
                />
                <div className="sticky md:-mb-nav md:top-nav md:-translate-y-nav md:h-screen md:pt-nav hiddenScroll md:overflow-y-scroll">
                  <section className="flex flex-col w-full max-w-xl gap-8 p-6 md:mx-auto md:max-w-sm md:px-0">
                    <div className="grid gap-2">
                      <Heading as="h1" format className="whitespace-normal">
                        {title}
                      </Heading>
                      {vendor && (
                        <Text className={'opacity-50 font-medium'}>{vendor}</Text>
                      )}
                    </div>
                    <OkendoStarRating productId={product.id} />
                    <ProductForm />
                    <div className="grid gap-4 py-4">
                      {description && (
                        <ProductDetail
                          title="Product Details"
                          content={description}
                        />
                      )}
                      {shippingPolicy?.body && (
                        <ProductDetail
                          title="Shipping"
                          content={getExcerpt(shippingPolicy.body)}
                          learnMore={`/policies/${shippingPolicy.handle}`}
                        />
                      )}
                      {refundPolicy?.body && (
                        <ProductDetail
                          title="Returns"
                          content={getExcerpt(refundPolicy.body)}
                          learnMore={`/policies/${refundPolicy.handle}`}
                        />
                      )}
                    </div>
                  </section>
                </div>
              </div>
            </Section>
            <Suspense>
              **<OkendoReviewsWidget productId={product.id} />**
            </Suspense>
            <Suspense>
              **<ProductSwimlane title="Related Products" data={id} />**
            </Suspense>
          </ProductOptionsProvider>
        </Layout>
      );
    }
    ```
    

## Step 2: Add Reviews Widget to a homepage

1. Open **index.server.tsx** and import `OkendoReviewsWidget`.
2. Add `<OkendoReviewsWidget />` (highlighted below) where you want the Reviews Widget to appear (this will show reviews for all products).

```tsx
/* **index.server.tsx */
**import { OkendoReviewsWidget } from '@okendo/shopify-hydrogen';**

export default function Homepage() {

  ...

  return (
    <Layout>
      <Suspense>
        <SeoForHomepage />
      </Suspense>
      {primaryHero && (
        <Hero {...primaryHero} height="full" top loading="eager" />
      )}
      <ProductSwimlane
        data={featuredProducts.nodes}
        title="Featured Products"
        divider="bottom"
      />
      {secondaryHero && <Hero {...secondaryHero} />}
      <FeaturedCollections
        data={featuredCollections.nodes}
        title="Collections"
      />
      {tertiaryHero && <Hero {...tertiaryHero} />}
      **<OkendoReviewsWidget />**
    </Layout>
  );
}
```