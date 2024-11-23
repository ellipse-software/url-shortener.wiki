`POST /create?link=<link>`

This will return the following JSON object:

```
{
  link: string
}
```

**Note:** `link` will return the key of the link. Therefore, to use it you will need to do something like `your.domain.com/<link>`.