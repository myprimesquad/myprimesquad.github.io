# ai.myprimesquad.com

The GitHub Pages site of the myprimesquad organization, served at https://ai.myprimesquad.com.

It only sets the custom domain (`CNAME`) and sends visitors to the showcase. Every project site of the organization
is served under this domain: the gallery in [myprimesquad/showcase](https://github.com/myprimesquad/showcase) is
https://ai.myprimesquad.com/showcase/.

DNS: the zone `ai.myprimesquad.com` is delegated from `myprimesquad.com` to Route 53 in a separate AWS account;
the domain is verified for the organization on GitHub (the `_github-pages-challenge-myprimesquad.ai` TXT record
must stay).
