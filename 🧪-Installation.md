1. Clone the latest version of the repository:

```
git clone https://github.com/ellipse-software/url-shortener.git
```

2. Install the dependencies using your favorite package manager:

```
npm/yarn/pnpm/bun install
```

3. Install and login to the CLI tool `wrangler`. if you haven't already:

```
wrangler login
```

4. Create a `wrangler.toml` file by copying the `example.wrangler.toml` file:

```
cp example.wrangler.toml wrangler.toml
```

5. Create three KV namespaces using the following commands:

```
wrangler kv namespace create LINKS
```

```
wrangler kv namespace create REVERSE_LINKS
```

```
wrangler kv namespace create LIMITS
```

After creating each namespace, replace the `ID` in your new `wrangler.toml` file with the newly generated `ID` after running each command. If you plan to change the namespace names, make sure to update the code accordingly.

Then, follow the [Deployment guide](https://github.com/ellipse-software/url-shortener/wiki/%F0%9F%9A%80-Deployment).