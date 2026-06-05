# Website, eCommerce & Portal Modules


---

## website


### Core
| Model | Description |
|---|---|
| `website` | Website instances (multi-website) |
| `website.page` | Website pages |
| `website.page.properties` | Page property settings |
| `website.menu` | Website navigation menus |
| `website.route` | Website URL routes |
| `website.rewrite` | URL redirects/rewrites |
| `website.controller.page` | Controller-based pages |
| `website.technical.page` | Technical pages (not CMS) |
| `website.configurator.feature` | Website setup wizard features |

### Visitors & Tracking
| Model | Description |
|---|---|
| `website.visitor` | Website visitors |
| `website.track` | Page visit tracking |

### SEO & Assets
| Model | Description |
|---|---|
| `website.assets` | Website-specific asset bundles |
| `website.snippet.filter` | Dynamic snippet data providers |

### Theme models
| Model | Description |
|---|---|
| `theme.ir.ui.view` | Theme view overrides |
| `theme.ir.asset` | Theme asset declarations |
| `theme.ir.attachment` | Theme attachments |
| `theme.website.page` | Theme pages |
| `theme.website.menu` | Theme menu items |

### Mixins (abstract)
| Model | Description |
|---|---|
| `website.seo.metadata` | Mixin: SEO fields (title, description, og tags) |
| `website.published.mixin` | Mixin: published/unpublished toggle |
| `website.published.multi.mixin` | Mixin: per-website published state |
| `website.multi.mixin` | Mixin: website_id field |
| `website.cover_properties.mixin` | Mixin: cover image properties |
| `website.searchable.mixin` | Mixin: website search integration |

---

## website_sale


| Model | Description |
|---|---|
| `product.ribbon` | Product ribbons (badges like "New", "Sale") |
| `product.public.category` | eCommerce product categories |
| `product.image` | Additional product images |
| `product.feed` | Product data feeds (Google Shopping, etc.) |
| `website.base.unit` | Base price units (per kg, per m², etc.) |
| `website.sale.extra.field` | Extra fields shown on eCommerce |
| `website.checkout.step` | Custom checkout steps |

Extended: `website`, `product.template`, `product.product`, `product.tag`

---

## website_sale_wishlist


| Model | Description |
|---|---|
| `product.wishlist` | Customer wish lists |

---

## website_sale_comparison


| Model | Description |
|---|---|
| `product.attribute.category` | Attribute categories (for comparison tables) |

---

## website_sale_collect


Extends `stock.warehouse`, `resource.calendar`, `delivery.carrier` for click-and-collect. No new models.

---

## website_blog


| Model | Description |
|---|---|
| `blog.blog` | Blogs |
| `blog.post` | Blog posts |
| `blog.tag` | Blog tags |
| `blog.tag.category` | Blog tag categories |

---

## website_forum


| Model | Description |
|---|---|
| `forum.forum` | Forums |
| `forum.post` | Questions and answers |
| `forum.post.vote` | Votes on posts |
| `forum.post.reason` | Moderation reasons |
| `forum.tag` | Forum tags |

---

## website_slides


| Model | Description |
|---|---|
| `slide.channel` | eLearning courses/channels |
| `slide.channel.partner` | Course enrollment |
| `slide.channel.tag` | Course tags |
| `slide.channel.tag.group` | Course tag groups |
| `slide.slide` | Slides (lessons) |
| `slide.slide.partner` | Slide completion per user |
| `slide.slide.resource` | Downloadable resources per slide |
| `slide.tag` | Slide tags |
| `slide.embed` | Embedded slide tracking |
| `slide.question` | Quiz questions on slides |
| `slide.answer` | Quiz answers |

---

## website_crm


Extends `crm.lead` with website UTM source. No new models.

---

## website_crm_partner_assign


| Model | Description |
|---|---|
| `res.partner.grade` | Partner grades (Gold, Silver, etc.) |
| `res.partner.activation` | Partner activation steps |

---

## website_hr_recruitment


Extends `hr.job` with website publication. No new models.

---

## portal


| Model | Description |
|---|---|
| `portal.mixin` | Mixin: portal access link on any model |

---

## mass_mailing


| Model | Description |
|---|---|
| `mailing.mailing` | Mass mailings (email campaigns) |
| `mailing.list` | Mailing lists |
| `mailing.contact` | Contacts in mailing lists |
| `mailing.subscription` | List subscription records |
| `mailing.subscription.optout` | Opt-out records |
| `mailing.filter` | Saved filters for mailings |

---

## link_tracker


| Model | Description |
|---|---|
| `link.tracker` | Tracked links (URL shortener) |
| `link.tracker.code` | Short codes |
| `link.tracker.click` | Click statistics |

---

## rating


| Model | Description |
|---|---|
| `rating.rating` | Customer ratings / feedback |
| `rating.mixin` | Mixin: adds ratings to any model |
| `rating.parent.mixin` | Mixin: aggregates child ratings |

---

## marketing_card


| Model | Description |
|---|---|
| `card.campaign` | Marketing card campaigns |
| `card.card` | Individual marketing cards |
| `card.template` | Card templates |
| `card.campaign.tag` | Campaign tags |
