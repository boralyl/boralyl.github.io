---
title: "Homelab Journey"
excerpt: >
  Discussing my new hobby, my homelab built on unraid.
categories:
  - homelab
tags:
  - unraid
classes: wide
header:
  image: /assets/images/0023_header.png
  image_description: "Unraid dashboard header"
  caption: "Unraid dashboard header"
---

A few months ago I built my first computer in over a decade and installed it into my server rack. My homelab is one of my new hobbies and trying out new self-hosted apps and maintaining it has been surprisngly fun.

## What is a homelab?

Simply put, it's a server that you run locally that runs various services. Typically these services are docker containers that you can easily spin up and test out. Using [docker](https://www.docker.com/) has made evaluating self-hosted projects extremely easy.

There are many advantages of running your own homelab server, a few being:

- Privacy - You own all of the data and don't need to share it with companies.
- Automation - You can automate many tasks by running containers like [Home Assistant](https://www.home-assistant.io/), [n8n](https://n8n.io/), etc.
- Quick evaluation of software - There are many self-hosted apps that just need a small `docker-compose.yml` file to get up and running on your network. I've been amazed at how many options are available and the quality of them.

## The spark

I started down this path when my Synology NAS was running out of disk space and I was out of bays in the enclosure. I had recently heard about [immich](https://immich.app/), and really wanted to take the plunge in order to migrate away from Google Photos. With the semi-recent news of [Synology only supporting their own drives](https://kb.synology.com/en-us/DSM/tutorial/Drive_compatibility_policies), I started looking into other options.

In the end it was a friend who introduced me to [Unraid](https://unraid.net/). He had been using it for a while and gave me a quick demo of his server. I also briefly looked at [proxmox](https://www.proxmox.com/en/) and [TrueNAS](https://www.truenas.com/) just to get an idea of the options available. I liked the idea of building my own NAS and decided to try Unraid.

The things that I liked about Unraid were:

- OS loads off of a USB stick and runs in memory, so no need for a HDD just for the OS.
- Can bring any combo of existing HDDs and create one large pool of data.
- Has data protection built-in via a [parity drive](https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/array-configuration/).
- Has an app store with a ton of docker templated apps that can easily be installed and managed via the UI.
- Has a [large community](https://forums.unraid.net/) for answering questions and getting inspiration.

## Hardware

I must admit, it had been a long time since I built a computer, so I was a little overwhelmed by the choices. I ended up using components similar to a build from this post: [Energy-Efficent Unraid Server Build](https://unraid.net/use-cases/energy-efficient-server).

I have a 16U server rack with space in it, so I opted to build a rack-mounted server. I ended up using the following hardware:

- [RackChoice MicroATX/Mini-ITX 2U Rackmount Server Chassis](https://www.amazon.com/dp/B0CH3JXKZF?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [Noctua NF-A8 PWM, Premium Quiet Fan, 4-Pin (80mm, Brown) ](https://www.amazon.com/dp/B00NEMG62M?ref=ppx_yo2ov_dt_b_fed_asin_title) - To replace the stock fans that came with the server chassis.
- [SIENSNET 150 NAS Board N355 Mini ITX Motherboard ](https://www.amazon.com/dp/B0DXBXKNCJ?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [CORSAIR RM650e (2025) Fully Modular Low-Noise ATX Power Supply](https://www.amazon.com/dp/B0DPR6YG4V?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [Crucial 32GB DDR5 RAM, 4800MHz CL40 Laptop Memory](https://www.amazon.com/dp/B09RVNMGFH?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [SAMSUNG FIT Plus 3.1 USB Flash Drive, 128GB](https://www.amazon.com/dp/B07D7PDLXC?ref=ppx_yo2ov_dt_b_fed_asin_title) - To install and load the Unraid OS
- 2x [Seagate Exos X18 ST14000NM000J 14 TB Hard Drive](https://www.amazon.com/dp/B09YNLYMZZ?ref=ppx_yo2ov_dt_b_fed_asin_title) - 1 for parity and 1 for the array
- [Corsair MP600 Elite 1TB M.2 PCIe Gen4 x4 NVMe SSD – M.2 2280](https://www.amazon.com/dp/B0CSG3V9GJ?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1) - SSD for a cache drive
- [Unraid Lifetime license](https://unraid.net/pricing) - I started with the 30 day trial and after evaulating it decided it was worth supporting the company and getting a Lifetime license.

I got things together with a little help from an LLM after the board initially didn't start up. It was user error and the LLM pointed me to the fact that motherboard was not being powered by the PSU.

Unfortunately on first boot, I heard some load clicking and whining from one of the Seagate HDDs. So after tracking down which one it was, I sent it back and received a replacement in a few weeks. It was a bit disappointing to not be able to use my server right away due to the bad HDD, but I patiently waited and eventually had the server up and running.

## Future

I have been using the server for about 2 months and am running about 25 docker containers. At this point I have a pretty good knowledge of Unraid and how it operates. I'm not going to go into any install instructions or anything of that nature (there are plenty of youtube channels for that).

For future posts, I'm going to highlight some of the apps I'm running, why I like them and what they are used for. There is so much software out there that you can host yourself that adds a lot of value. Some may even end up replacing commercial software that I currently am paying subscriptions for (more on this in future posts).
