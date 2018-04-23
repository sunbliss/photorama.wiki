<h2>How to get SSL on Jekyll?</h2>
    <p>If your website or Jekyll blog URL is in the format 
	     <code class="highlighter-rouge">username.github.io</code> 
	     then you can use https right away just by enforcing it. But before you do that, verify if 
	     <code class="highlighter-rouge">https://username.github.io</code> 
         renders the same thing and you see a green padlock before the URL.
    </p>
    <p>If it works but you do not see a green padlock then the reason must be that your website is requesting something from a non-secure (http) server. Read <a href="#warning-1">warning</a> to solve this.
    </p>

<h3>Enforce https</h3>
     <p>If you are not using a custom domain name then you can use the <strong>Enforce HTTPS</strong> option found in settings page. It redirects the website to https from server side which is better than doing it from client side.</p>
     <p><img src="https://blog.webjeda.com/images/github-pages-enforce-https.png" alt="Github Pages enforce https" /></p>
     <p>If you are using a custom doamin then this option will not be available. You have to skip to this <a href="#ssl-on-custom-domain">step</a>.
     </p>
     <p>If you want to do it from the client side(not recommended) then use this JavaScript code at the top of your website to redirect to https. Change <strong>username</strong> to your GitHub username.
     </p>
     <figure class="highlight">
     	<pre><code class="language-js" data-lang="js"><span class="kd">var</span> <span class="nx">host</span> <span class="o">=</span> <span class="s2">"username.github.io"</span><span class="p">;</span>
<span class="k">if</span> <span class="p">((</span><span class="nx">host</span> <span class="o">==</span> <span class="nb">window</span><span class="p">.</span><span class="nx">location</span><span class="p">.</span><span class="nx">host</span><span class="p">)</span> <span class="o">&amp;&amp;</span> <span class="p">(</span><span class="nb">window</span><span class="p">.</span><span class="nx">location</span><span class="p">.</span><span class="nx">protocol</span> <span class="o">!=</span> <span class="s2">"https:"</span><span class="p">))</span>
    <span class="nb">window</span><span class="p">.</span><span class="nx">location</span><span class="p">.</span><span class="nx">protocol</span> <span class="o">=</span> <span class="s2">"https"</span><span class="p">;</span></code></pre>
    </figure>

<h3>Change Canonical URL to https</h3>
     <p>You should let search engines read your content only in https site. Use canonical URL in the head section.
     </p>
     <figure class="highlight">
     	<pre><code class="language-html" data-lang="html"><span class="nt">&lt;link</span> <span class="na">rel=</span><span class="s">"canonical"</span> <span class="na">href=</span><span class="s">"https://username.github.io"</span> <span class="nt">/&gt;</span></code></pre>
     </figure>
     <p>for Jekyll, it should be
     </p>
     <figure class="highlight">
     	<pre><code class="language-html" data-lang="html"><span class="nt">&lt;link</span> <span class="na">rel=</span><span class="s">"canonical"</span> <span class="na">href=</span><span class="s">"{{ site.url }}{{site.baseurl}}{{ page.url }}"</span> <span class="nt">/&gt;</span></code></pre>
     </figure>
     <p>Make sure that the <strong>url</strong> is https in <strong>_config.yml</strong>. Also use 
     	<code class="highlighter-rouge">enforce_ssl</code> parameter.
     </p>
     <figure class="highlight">
     	<pre><code class="language-yml" data-lang="yml"><span class="s">url</span><span class="pi">:</span> <span class="s">https://username.github.io</span>
<span class="s">enforce_ssl</span><span class="pi">:</span> <span class="s">username.github.io</span></code></pre>
    </figure>
    <p>This way, there will be no trace of your <strong>http</strong> website anywhere on the internet even though it works.</p>

<h2>SSL on custom domain</h2>
<p>If you are using a custom domain, say 
	<code class="highlighter-rouge">yoursite.com</code> then you may have to use a different approach. If enforcing works then great! Otherwise follow the procedure given below.
</p>


<h3>Step 1: Migrate DNS to CloudFlare</h3>
<p><a href="https://www.cloudflare.com/" rel="nofollow" target="_blank">CloudFlare</a> is a CDN service which offers pretty decent service on free account. I’m using CloudFlare for all my websites. CDN provides local copies of the website through a nearby server so that there is no delay in website loading.</p>
<p>It also has other advantages like handling DNS, analytics, providing SSL certificate - flexible and paid, firewall, speed optimization, caching etc., Watch the video on their website to know how it works. And it doesn’t matter where you have bought your domain and where you are hosting your website.</p>
<p><img src="https://blog.webjeda.com/images/add-site-cloudflare-jekyll-ssl.jpg" alt="Add a site cloudflare jekyll ssl" /></p>
<p>Among these, we are concentrating only on DNS handling. So create an account in CloudFlare. Now select <strong>Add site</strong> option, enter your domain and click on <strong>Begin scan</strong>.</p>
<p>Once the scanning is done, click on <strong>Continue to setup</strong> where you will see an option to verify all your DNS records. You don’t have to change anything here. click on <strong>Continue</strong>.</p>
<p class="clear">Now select a package that suits your requirement. I would suggest you to try the free version first and then upgrade if you like their service.</p>
<p class="right half"><img src="https://blog.webjeda.com/images/change-dns-cloudflare-jekyll-github-ssl.jpg" alt="change DNS CloudFlare Jekyll GitHub ssl" /></p>
<p>Now is the crucial part where you have to change the name servers (NS31.DOMAINCONTROL.COM) in your domain registrar to the following or whichever is provided to you by CloudFlare.</p>
<figure class="highlight clear">
	<pre><code class="language-css" data-lang="css"><span class="nt">dan</span><span class="nc">.ns.cloudflare.com</span>

<span class="nt">may</span><span class="nc">.ns.cloudflare.com</span></code></pre>
</figure>
<p>You have to login to your domain registrar and add these custom name servers. Once it is done, click on <strong>Continue</strong>. It may take a while to reflect the changes but once it is successfully done, you will see a <strong>Status: Active</strong> message on CloudFlare.
</p>

<h3>Step 2: Use ‘Flexible SSL’</h3>
<p><img src="https://blog.webjeda.com/images/cloudflare-flexible-ssl-jekyll.jpg" alt="cloudflare flexible ssl jekyll" /></p>
<p>Now navigate to <strong>Crypto</strong> option in CloudFlare. You should see an option called <strong>SSL</strong>. In the drop-down menu select <strong>Flexible</strong>. This is all the changes we need to do in the server end.</p>


<h3>Step 3: Changes to be made in CloudFlare</h3>
<p><img src="https://blog.webjeda.com/images/cloudflare-https-redirect-page-rule-jekyll-ssl.png" alt="cloudflare https redirect page rule jekyll ssl" />
</p>
<p>Use <strong>Page-rule</strong> to redirect http to https. Use * symbol to create dynamic patterns that match many URLs.
</p>
<div class="clear"></div>
<p>If you prefer to redirect in the website then use the below JavaScript code. I would recommend using CloudFlare Page-rule instead of this.</p>
<p>Follow the enforcing procedure.</p>
<p>Use this JavaScript at the top of the default template. Replace <strong>yoursite</strong> with your domain name.</p>
<figure class="highlight">
	<pre><code class="language-js" data-lang="js"><span class="kd">var</span> <span class="nx">host</span> <span class="o">=</span> <span class="s2">"yoursite.com"</span><span class="p">;</span>
<span class="k">if</span> <span class="p">((</span><span class="nx">host</span> <span class="o">==</span> <span class="nb">window</span><span class="p">.</span><span class="nx">location</span><span class="p">.</span><span class="nx">host</span><span class="p">)</span> <span class="o">&amp;&amp;</span> <span class="p">(</span><span class="nb">window</span><span class="p">.</span><span class="nx">location</span><span class="p">.</span><span class="nx">protocol</span> <span class="o">!=</span> <span class="s2">"https:"</span><span class="p">))</span>
   <span class="nb">window</span><span class="p">.</span><span class="nx">location</span><span class="p">.</span><span class="nx">protocol</span> <span class="o">=</span> <span class="s2">"https"</span><span class="p">;</span></code></pre>
</figure>


<h3>Step 4: Changes to be made in the website</h3>
<p>Your website is NOW ready for SSL. Check again if the https link is working(all pages of the website). If not troubleshoot using the <a href="#warning-1">warning</a>.
</p>
<p>Use canonical URL in the head section to let search engines know that you are using https.
</p>
<figure class="highlight">
	<pre><code class="language-html" data-lang="html"><span class="nt">&lt;link</span> <span class="na">rel=</span><span class="s">"canonical"</span> <span class="na">href=</span><span class="s">"{{ site.url }}{{ page.url }}"</span> <span class="nt">/&gt;</span></code></pre>
</figure>
<p>Make sure that the <strong>url</strong> is https in <strong>_config.yml</strong> and use 
	<code class="highlighter-rouge">enforce_ssl</code> parameter
</p>
<figure class="highlight">
	<pre><code class="language-yml" data-lang="yml"><span class="s">url</span><span class="pi">:</span> <span class="s">https://yoursite.com</span>
<span class="s">enforce_ssl</span><span class="pi">:</span> <span class="s">yoursite.com</span></code></pre>
</figure>
<div id="warning-1"></div>
<p class="r">All the resources that are requested by a <strong>ssl</strong> activated website should also be secured. That is, if you request any file with a <strong>http</strong> link then the green padlock will not appear. In order to avoid that use relative url. For example, instead of 
	<code class="highlighter-rouge">http://yoursite.com/css/webjeda.css</code> use 
	<code class="highlighter-rouge">//yoursite.com/css/webjeda.css</code>
</p>

<p>This article is written by <span itemprop="author"><strong><a href="https://github.com/sharu725/">sharu725</a></strong></span>. Read the original article at <a rel="nofollow" href="https://blog.webjeda.com/jekyll-ssl/">SSL Certificate (Https) For Jekyll</a>.</p>