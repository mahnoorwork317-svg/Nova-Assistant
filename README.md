# Nova: put it online

1. Get an API key at https://platform.claude.com, add credit and set a spend limit.
2. Upload everything in this folder (keeping the `api` folder) to a new GitHub repository.
3. On https://vercel.com choose Add New > Project and import it.
4. Add the environment variable ANTHROPIC_API_KEY, then Deploy. Never put the key in code.
5. Test Chat and Scam on the .vercel.app address.
6. Custom domain: Vercel > Settings > Domains, then add the DNS records at your domain seller.

Before sharing: add rate limiting (Vercel Firewall), since visitors use your API credit.
Chat and scam messages go to your server and Anthropic. Photos and history stay in the visitor's browser.
Plan prices are samples and no payment is taken. Vercel's free plan is for non-commercial use.
