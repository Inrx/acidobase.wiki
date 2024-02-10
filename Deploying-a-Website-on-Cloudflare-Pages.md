# Deploying a Website on Cloudflare Pages with Custom Domain (Correctly)
Deploying an Hugo website on Cloudflare Pages is fairly simple. 
The documentation on Cloudflare Pages is clear and simple, even for someone inexperienced. However, once you try to shoot for perfection, you have to dig around to get all the information you need. 

This how-to guide has the intent to document all the research and discoveries I've done to get the website working at my liking. *This Wiki assumes you already have you website deployed to Cloudflare Pages.*

## Creating a Custom Domain
Creating and applying a custom domain is simple. I believe that using Cloudflare Dashboard is intuitive.

Create an account, login and go to *Domain Registration* and select *Register Domains*. 
After that process you need to setup you DNS records. What I've learned is that you should create a `CNAME` version for `www`. Fear not, Cloudflare Dashboard pretty much walks you through this process. 

 
##

## Improving Search 
I had a problem with Google Search: some results had `www`, others had not. 