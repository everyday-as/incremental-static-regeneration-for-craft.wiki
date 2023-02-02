After enabling live previews in the plugin's settings, the plugin will add a new preview target on entries that have URIs automatically for you.

The way this essentially works may be best explained by the [Next.JS documentation](https://nextjs.org/docs/advanced-features/preview-mode), but I'll make a brief explanation anyway:

When you hit the preview button in Craft, or hit the view button for a draft we will redirect the user(or iframe request) to an API hosted by your front-end code (`previewEndpoint`) with the following query parameters:

```
uri
site
secret
```

In NextJS this endpoint needs to set some cookies using `res.setPreviewData()` in order to indicate to getStaticProps that the current request should fetch fresh data immediately. Depending on how you communicate with Craft you now need to pass the token from Craft into GraphQL (using a `?token=` query parameter), the elements API or whatever other magic you've got going on.

An example of a preview redirect API (for example `/api/preview.ts`) could be:

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import {getLocaleByCraftSite} from "../../helpers/utils";
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method !== 'GET') {
    return res.status(404)
  }

  const secret = req.query.secret as string
  const site = req.query.site as string
  let uri = req.query.uri as string

  const craftLivePreviewToken = req.query['x-craft-live-preview'] as string
  const craftPreviewToken = req.query['x-craft-preview'] as string
  const token = req.query['token'] as string

  if (secret !== process.env.INCREMENTAL_GENERATION_SECRET) {
    return res.status(401).json({message: 'Invalid token'})
  }

  if (!uri) {
    return res.status(422).json({message: 'No uri supplied'})
  }

  if (!site) {
    return res.status(422).json({message: 'No site supplied'})
  }

  const locale = getLocaleByCraftSite(site)

  if (uri === "/__home__") {
    uri = ""
  }

  if (!craftLivePreviewToken && !craftPreviewToken || !token) {
    return res.redirect(`/${locale}${uri}`)
  }

  res.setPreviewData({
    uri,
    site,
    token
  })

  return res.redirect(`/${locale}${uri}`)
}
```

Again, you may have to remove the locale/getLocaleByCraftSite variable and function or implement your own.