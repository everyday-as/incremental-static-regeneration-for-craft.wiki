After configuring the ISR endpoint and a secret key you need to prepare your front-end API to consume the following query parameters in a POST request:

```
uri
site
```

`uri` is the path to the entry in Craft. Site is the site handle, which you may or may not need to use depending on your front-end's i18n implementation (or lack thereof).

An example of a revalidate API endpoint (`pages/api/revalidate.ts`) for ISR in Next.js for use with this plugin is:

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { getLocaleByCraftSite } from "../../helpers/utils";

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method !== 'POST') {
    return res.status(404)
  }

  if (req.headers.authorization !== process.env.INCREMENTAL_GENERATION_SECRET) {
    return res.status(401).json({message: 'Invalid token'})
  }

  const uri = req.query.uri as string
  const site = req.query.site as string

  if (!uri) {
    return res.status(422).json({message: 'No uri supplied'})
  }

  if (!site) {
    return res.status(422).json({message: 'No site supplied'})
  }

  if (uri === '/') return

  const locale = getLocaleByCraftSite(site)

  try {
    await res.revalidate(`/${locale}${uri}`)

    return res.json({ revalidated: true })
  } catch (err) {
    return res.status(500).send('Error revalidating')
  }
}
```

This code obviously won't work right out of the box for you, for example you may need to remove the use of `getLocaleByCraftSite`, or implement a similar function yourself.

You can read more about how to implement ISR in NextJS here: [https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration](https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration)