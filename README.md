### GBase Knowledge Doc 

### 注意
1. Cludflare 那边对 docs.gbase.ai 配置的DNS指向了 vercel-dns，这没问题，因为 Mintlify 官方背后在使用 vercel
2. 另一个三方域名：gbaseknowledge.mintlify.app
3. 当前文档的 Mintlify 数据在另一个 support@sparticle.com 的Github账户上，两步认证绑定在shuirong的手机上？？

# GBase docs


Click on `Use this template` to copy the Mintlify starter kit. The starter kit contains examples including

- Guide pages
- Navigation
- Customizations
- API Reference pages
- Use of popular components

### Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mintlify) to preview the documentation changes locally. To install, use the following command

```
npm i -g mintlify
```

Run the following command at the root of your documentation (where docs.json is)

```
mintlify dev
```

### Publishing Changes

Install our Github App to auto propagate changes from your repo to your deployment. Changes will be deployed to production automatically after pushing to the default branch. Find the link to install on your dashboard. 

#### Troubleshooting

- Mintlify dev isn't running - Run `mintlify install` it'll re-install dependencies.
- Page loads as a 404 - Make sure you are running in a folder with `docs.json`
