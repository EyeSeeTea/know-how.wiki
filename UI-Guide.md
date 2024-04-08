## Adopting Next-Gen Image Formats

W3C recently published an draft on [Web Sustainability Guidelines (WSG)](https://w3c.github.io/sustyweb/glance.html#abstract) where they make a point about taking a [more sustainable approach to image assets](https://w3c.github.io/sustyweb/#take-a-more-sustainable-approach-to-image-assets). After avoiding all unnecessary assets at the design phase, it is suggested to optimize and compress images, which is where next-gen formats can come in handy.

To create more environmental and accessible apps at EST, consider using WebP format instead of JPEG and PNG. WebP It's widely adopted, has broad compatibility, and offers transparency and animation support.

Its use results in smaller file sizes, which reduces data transfer and lowers storage requirements, leading to overall energy savings for data storage, servers, and even end-user devices.

Additionally, smaller file sizes mean improved performance, and are especially beneficial for users in low-bandwidth areas, making WebP a great choice for boosting accessibility and social equity too.

To manually convert JPEG or PNG files to WebP, [Squoosh](https://squoosh.app/) app is recommended.



## Using CSS Logical Properties

While physical properties (left, right, top, bottom) refer to fixed positioning and are not sensitive to different writing systems and directions, logical properties are. This distinction is incredibly useful when creating a website in multiple languages. By using logical properties, we ensure that our layout displays correctly, whether the page is set to languages written from left to right (like English), those written from right to left (like Arabic), or even those written vertically (like Japanese).

### Logical properties

- `inline-start` (analog to `left`)
- `inline-end` (analog to `right`)
- `block-start` (analog to `top`)
- `block-end` (analog to `bottom`)

### What properties can we use as logical with full browser support?

- Margins, borders, paddings 
- Floating, positioning
- Text alignment

```ts
margin-block-end: 40px;
border-inline-start: 1px;
padding-block: 20px;

float: inline-end; 
clear: inline-start;
inset-block-end: 100%;

text-align: start;
```

You can check the full list of logical properties [here](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Logical_Properties).


**Note:** shortcuts such as `padding: 10px 20px` apply physical properties, which can create issues when working with vertical writing modes. To avoid complications, only use the `padding` shortcut when all four sides have the same value. Otherwise, it's recommended to use separate `padding-inline` and `padding-block` properties to ensure proper formatting and consistency.

```ts
// Avoid this
padding: 10px 20px;

// Do this instead
padding-block: 10px;
padding-inline: 20px;
  
// This one is fine as the four values are the same
padding: 13px;

// Logical shortcuts
margin-block: 10px 20px; 
// analog to
margin-block-start: 10px;
margin-block-end: 20px;