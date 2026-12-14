Simple Stack is a PHP SaaS starter kit from Flavr Web Dev: the full source of a working product with sign-in, Stripe billing, an admin panel and a member app, on plain PHP and SQLite.

[Buy Simple Stack](https://getsimplestack.com) · Launch price £49 + VAT · £99 + VAT from 1 February 2027.

This repository is a product guide. The source comes in the paid download.

## What you get in version 1.1.4

The sites use plain PHP, SQLite, server-rendered HTML and jQuery. There’s no PHP framework or frontend build step.

| Site type and live demo | What you can build | Folder under `sites/` |
| --- | --- | --- |
| [Subscription SaaS](https://saas.getsimplestack.com/) | Give members access based on their recurring Stripe plan. | `subscription-saas` |
| [Digital downloads](https://downloads.getsimplestack.com/) | Sell a file once and give the buyer a protected download. | `digital-downloads` |
| [Usage credits](https://credits.getsimplestack.com/) | Deduct credits for each export, lookup or other action. | `credit-usage` |
| [API product](https://api.getsimplestack.com/) | Issue API keys, set rate limits and charge credits per call. | `api-product` |
| [AI image studio](https://images.getsimplestack.com/) | Generate images with fal.ai and store them in Cloudflare R2. | `image-studio` |
| [Mobile app backend](https://app.getsimplestack.com/) | Connect the included iOS and Android clients to a JSON API. | `app-backend` |
| [Client sites & CMS](https://cms.getsimplestack.com/) | Let clients edit pages in the admin panel. The CMS is on by default in `showcase` and optional in the other profiles. | `showcase` includes all features |

The demos use sample data. You’ll need your own service accounts for live payments or image generation.

## Working with a coding agent

Each site’s `AGENTS.md` explains how the installer handles shared files.

> In a buyer bundle, install inside the extracted `sites/<profile>` folder first:
> the installer copies shared public assets into the site.

**Pick something else if…** you want Laravel’s routing, migrations and Eloquent models. A Laravel starter kit will give you those conventions from day one.

## Commercial licence

One named person or legal entity can use the purchased version for life, modify it and build unlimited commercial products and client projects. You can deliver a finished, deployed product to a client. You can’t redistribute, publish or resell the starter or share buyer-only materials. A client who needs their own reusable copy must buy a licence unless the seller agrees otherwise in writing.

The buyer ZIP contains the full commercial terms. This repository’s [licence](LICENSE) covers only this README.
