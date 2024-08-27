[Medium: Adding custom domain to Heroku App](https://imranhsayed.medium.com/adding-your-custom-domain-to-heroku-app-cdd68d2db67f)

Purchased domain register365 -> jwalshedev.ie

Heroku generate DNS target 
```
adjacent-fig-xeg4igusiwvdnzgtvfvff75b.herokudns.com
```
This for www.jwalshedev.ie
```
polished-daffodil-lt3ud9tpf1mpwrnebo3bq15g.herokudns.com
```

ChatGPT suggesting cloudflare

![cloudflare](img/cloudflare.png)

![nameservers](img/nameservers.png)


You need to ensure that Cloudflare’s nameservers are correctly set at your domain registrar before adding the Heroku-specific DNS records in Cloudflare. Once Cloudflare is active, you can configure all necessary DNS settings, including the CNAME record for Heroku.


![cloudActive](img/cloudActive.png)

![herokutarget](img/herokutarget.png)

![herokuwrking](img/herokuwrking.png)

![deployed](img/deployed.png)



