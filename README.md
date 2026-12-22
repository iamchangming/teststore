# Contoso Test Goods: test store for Google Merchant Center

A static test store (3 products, prices, returns, contact) that you can host free on GitHub Pages.

## 1. Publish on GitHub Pages
1. In GitHub, create a public repository named `teststore`.
2. Upload every file in this folder: the html pages, style.css, the images folder, products.tsv.
3. Go to Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After about a minute the site is live at `https://YOUR-GITHUB-USERNAME.github.io/teststore/`.

## 2. Fill in the placeholders
- contact.html: replace the email, phone and address placeholders. Use a test mailbox, not your work email.
- products.tsv: replace `YOUR-GITHUB-USERNAME` in every link and image_link.

## 3. Merchant Center
1. On "Your store's website", enter `https://YOUR-GITHUB-USERNAME.github.io/teststore/`.
2. To verify the site, choose the HTML tag method. Paste the meta tag into the `<head>` of index.html,
   on the line after the comment "Paste your Google Merchant Center verification meta tag", commit, then click Verify.
3. Add products: Products > Add products > Add from a file, and upload products.tsv.

## Notes
- "Buy now" opens the contact page; there is no real checkout. Google may disapprove products for that.
  For SI import testing, an unverified domain or unapproved products should still be enough.
- GitHub Pages sites under github.io share a domain. If Merchant Center refuses to claim a github.io URL,
  use a custom domain or a Shopify trial store instead.
