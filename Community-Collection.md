The Community Collection is a collection of OpenSource custom granulate functions by the community for the community that can be be used in conjunction with `granulateCustom`. Below you can find all submitted and accepted custom granulate functions.

To submit your own custom granulate function, create a new discussion in the [Community Collection](https://github.com/meezwhite/p5.grain/discussions/categories/community-collection) category.

Please make sure to always give proper attribution to creators when using their custom granulate functions. 💞

---

### granulateFuzzify
by [meezwhite](https://twitter.com/meezwhite) (MIT License)

Fuzzify and granulate by the given amount and fuzziness.

| Argument | Type | Description |
| --- | --- | --- |
| `amount` | `Number` | The amount of granularity that should be applied after fuzzifying. |
| `fuzziness` | `Number` | (optional) The amount of fuzziness that should be applied before granulating. (default: 2) |
| `alpha` | `Boolean` | (optional) Specifies whether the alpha channel should be granulated. (default: false) |

#### Snippet
```js
/**!
 * p5.grain.granulateFuzzify
 * @license MIT
 * @copyright meezwhite
 */
function granulateFuzzify(amount, fuzziness, alpha) {
    amount = round(Number(amount));
    fuzziness = round(Number(fuzziness)) || 2;
    alpha = Boolean(alpha) || false;
    const modN = (4 * width * pixelDensity()) + (4 * fuzziness);
    granulateCustom((index) => {
        const indexN = index + modN;
        if (pixels[indexN]) {
            pixels[index] = round((pixels[index] + pixels[indexN])/2);
            pixels[index+1] = round((pixels[index+1] + pixels[indexN+1])/2);
            pixels[index+2] = round((pixels[index+2] + pixels[indexN+2])/2);
            if (alpha) {
                pixels[index+3] = round((pixels[index+3] + pixels[indexN+3])/2);
            }
        }
        granulateChannels(amount, alpha);
    });
}
```

#### Usage
```js
granulateFuzzify(42);
// granulateFuzzify(42, 2);
// granulateFuzzify(42, 2, false);
```

---