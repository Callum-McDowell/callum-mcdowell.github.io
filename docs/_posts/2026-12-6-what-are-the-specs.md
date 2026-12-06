---
layout: post
date:   2026-12-06 23:32:01 +1300
title:  "Why is this blog the way it is?"
description: "The tech stack and design decisions behind this blog"
categories: misc
---

It's practically a law that the first post in a software developer's blog is about the blog's tech stack and how the blog is served. In my observations, there's a 50/50 chance it's also the last post. Here's hoping that's not the case this time.

## Backend

### Host

This site is hosted on GitHub using GitHub Pages' generous free plan.

Cloudflare also has a great free offering, Cloudflare Pages, which grants more flexibility and control over the site (on the continuum of blog hosting, GitHub Pages lies closer to WordPress while Cloudflare Pages lies closer to a VPS). GitHub won out because it required barely any setup, on account that I was already using GitHub to host this site's git repo.

### Site

GitHub Pages is a static site hosting service. Static sites serve pre-generated pages to visitors. The pages don't depend on persistent state (for example, a database) and don't change (at least, not unless I manually edit the page)*, which makes the site really simple to run, easy to cache, and cheap to serve. This is why the GitHub and Cloudflare offerings can be so generous.

GitHub Pages uses Jekyll as the static site generator, for which I've written a custom theme.

*I say this like static sites are an exception from the norm, but honestly, modern SPAs load so much dynamically that they might as well be considered static sites. My blog doesn't need a database, though, so there.

## Frontend

### HTML and CSS

I'm not a web dev by trade, so please forgive any beginner mistakes. The code is typed by hand and reviewed by AI--typed by hand since I'm doing this as a hobby, and a hobby is about learning, not efficiency.

As I mentioned earlier, the site uses a custom theme for Jekyll. The theme is written in raw HTML and CSS, and my guiding principle was **simple and small**, to the extent that I don't even set a custom font (more on that later). Hopefully your system/browser font looks as good to me as it does to you!

The CSS is inspired by <http://bettermotherfuckingwebsite.com/> and "[100 Bytes of CSS to look great everywhere](https://gist.github.com/JoeyBurzynski/617fb6201335779f8424ad9528b72c41)". I extended it with [system colours](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/system-color) for a quick 'n' dirty (accessible!) light and dark colour scheme, plus added some styling for elements like the header and footer.

I am trying to be mindful of keeping page sizes small and in the low-KB range. There are plenty of accessibility, environmental, and ethical reasons to minimise the size of your web pages, but I think I'm also tainted with the embedded firmware mindset, which is opposed on principle to multi-KB (or heaven forbid, MB) extravagances. Here are some of the more reasonable reasons to make your site data-savvy, from people more articulate than me:

- [Dan Luu's "How web bloat impacts users with slow devices"](https://danluu.com/slow-device/),
- [Paul Coldren's "Engineering for Slow Internet"](https://brr.fyi/posts/engineering-for-slow-internet) (in Antarctica!),
- and [Low Tech Magazine's "About the Solar Powered Website"](https://solar.lowtechmagazine.com/about/the-solar-website/).

My concession to vanity is that I like images. I try to compress them as JPGs, but I'm not shy about adding them if I like 'em. I'm also bundling Rouge's CSS stylesheets for pretty code-block styling.

### Fonts

I'm resisting specifying a custom font on account of most default system/browser fonts being perfectly good on modern devices.

However, if I do cave, I'll probably use [Atkinson Hyperlegible Font](https://www.brailleinstitute.org/freefont/).

### JS

No ads, no tracking scripts, no JavaScript at all on most pages. I am a believer in the NoScript extension. JavaScript will only be used for [non-fluffy](https://justfuckingusehtml.com/) dynamic/interactive content.

## Tests

Alright, you got me. I don't have any tests. Sue me: it's a small static site, and I'm not paid to work on it 🤠.
