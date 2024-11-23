You can directly create a link using the API programmatically, or to use ShareX as a link shortener.

### API

`POST /create?link=<link>`

This will return the following JSON object:

```
{
  link: string
}
```

**Note:** `link` will return the key of the link. Therefore, to use it you will need to do something like `your.domain.com/<link>`.

### ShareX

To use ShareX as a link shortener, import the configuration from the following URL:

```
https://raw.githubusercontent.com/ellipse-software/url-shortener/refs/heads/main/sharex.sxcu
```

<div>
<img alt="Step 1" src="https://direct.uploads.gg/mUbLvWvWV" width="25%">
<img alt="Step 2" src="https://direct.uploads.gg/i2hL5a6DS" width="25%">
</div>

**Note:** Make sure you change `your.domain.com` with your actual domain.