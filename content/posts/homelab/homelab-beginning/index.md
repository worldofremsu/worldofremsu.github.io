---
title: "Beginning of the Homelabbing Journey"
date: 2026-12-05
draft: true
tags: [homelab, self-hosted, proxmox, Docker, debian]
series: []
toc: true
description: "From an old laptop to dedicated multi-server infrastructure"
# cover: "cover.webp"
---


Introduction
------------

This is a traditional story of anyone who has ever tried self-hosting: From wiring up an old laptop to your router to block any pesky ads on any device in the network, all the way to building a dedicated infrastructure that now serves as your personalised Netflix, cloud storage, and so on.

There are various reasons why people tend to join the world of self-hosting, some more justified than others:

1. **Own your data** -- When you self-host, your files and photos live on your server, so no company has access to it. In 2026, with companies profiting from customer data and using your personalised data to train their AI models, many often feel they want to gain back control of their own data.
2. **Stacking subscriptions and price hikes** -- Closely related to the first point, subscription fees stack up and increase constantly: Netflix fees increased [yet again](https://www.moneysavingexpert.com/news/2026/09/netflix-hiking-prices-again/), and is now filled with ads and cloud providors like [Apple](https://9to5mac.com/2026/07/17/apple-raises-icloud-subscription-prices-in-several-countries/) and [Google](https://www.getpricepulse.com/blog/google-workspace-price-increase-2025.html) bumping service costs with no end in sight.
3. **Dependency on ecosystems** -- It becomes increasingly difficult to leave a well-established ecosystem, which also helps SaaS companies to change pricing, kill features, or shut down services completely. Many self-hosted apps are open-source, meaning it is easy to test various tools and pick the ones that you find best for your workflow with little to no tinkering.
4. **Learn and tinkering** -- As an engineer, this is one of the best ways to not only save money, but to learn useful skills. Although many apps often require little to no tinkering, there is always way to make your own life a tiny bit harder with extra tinkering.

It's not all sunshine and rainbows
----------------------------------

Although many of the reasons seem compelling at first, there are common misconceptions to all of them. Often seen in community boards like [r/selfhosted](https://www.reddit.com/r/selfhosted/) and [r/homelab](https://www.reddit.com/r/homelab/), people start with something as simple as an old laptop or RaspberryPi to block ads, slowly growing their infrastructure to full-sized server racks.

The cost-savings might be there in the beginning, but as soon as you start looking into buying old mini PCs or building a NAS, the costs rack up and you can quickly kiss goodbye to saving money on subscription fees.

Additionally, the cost of learning and tinkering with hosting personal services that are running 24/7, you also become the sole person to ensure the services are up and running, and that your partner or family can access their cloud storage at any given time. (Your family practically becomes your beta testers...)

My personal journey
-------------------

As most people, I started my self-hosting and homelabbing journey with an old laptop. I borrowed this from my partner, installed a Proxmox server to it, and started running an AdGuard to block ads in our local internet. I disassembled an old 2TB hard drive from my old PS4 and installed this onto the laptop. However, I quickly disposed this setup, as the laptop was old and had to be on 24/7 and often had its power cut. This slowed the internet on all our devices, as the DNS would drop and all requests would be re-directed through a secondary DNS.

I later bought 3 fanless mini PCs that cost me around £60. Plan was to hook one directly to the router and have my entire stack run on it, second to run gaming servers and have access to the outside internet, and thirdly, my personal Netflix using an "_arr_" stack (More about this later!). This setup has worked wonders, and I will be covering this more thoroughly in future posts. However, all my data was stored on this old HDD from my PS4 through a usb-connection, and backups on secondary hard drive, also connected via usb.

As I realised that now all my photos and files are stored in a system where one faulty connection could compromise all my photos, I leaned into building a NAS -- instead of buying a dedicated NAS, I thought it'll be fun to build this yourself as well!

So as of writing this, my homelab comprises of few mini PCs, and a NAS built with parts mainly haggled from eBay.

What to expect from this?
-------------------------

The reason I'm writing this in the first place, is to share my journey and hopefully drive more people into tinkering with self-hosted systems.

In this blog, I plan on publishing posts about my homelab and how you can set up your own self-hosted services. I will occasionally provide tutorials, explain my self-hosted stack, and report on issues that others might face when starting self-hosting.
