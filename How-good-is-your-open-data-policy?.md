---
layout: post
title: [Human Centered Design to drive the development of baseline health facility data with Healthsites – A Year of Blogs – May 2020]
postID: [unique-post-id]
category: [category]
banner: [url of banner image]
date: 2020-05-29
author: [Mark Herringer]
excerpt: [In this article we concentrate on Human Centered Design and how it will help us to build a platform that meets the needs of the people using it.]
published: true
tags: [tag1, tag2]
permalink: /blog/:year/:month/:day/:title/
lang: en
---

# Human Centered Design to drive the development of baseline health facility data with Healthsites – A Year of Blogs – May 2020

<figure>
<img src="https://arcmaps.s3.amazonaws.com/share/blog-pictures/missingmaps-blog_20200529_photo1.png">
<p class="caption">[Lamine](https://twitter.com/lamineyasey) Mapping health facilities in Saint Louis, Senegal</p>
</figure>

Gathering an open, global dataset for healthcare data is something that healthsites.io is passionate about. Deciding how and what to gather for such a global dataset is a challenge. There are many stakeholders and many aspects of a given facility that could be collected. Healthsites is embarking on this with a user centered design approach. Our goal is to build a platform that collates data that is relevant to the questions that healthcare facility users need answered. In this article we concentrate on Human Centered Design and how it will help us to build a platform that meets the needs of the people using it.

We want you to share user stories.

# What is user Human Centered Design?

A Human Centered Design approach to design drives the requirements and functionality of a platform based on the direct needs expressed by its users. We can express these needs in simple sentences that share a common structure : 

### As a <..........> I would to <..........> so that I can <..........>

Let’s look at some tangible examples, one from chatting with an expectant mother and one from a conversation with a civil servant working for a health ministry:

As a pregnant mom expecting twins I would like to know where the nearest emergency care facility is so that I can  plan for potential complications during childbirth.

As a ministry of health data administrator, I want to know how long it takes citizens to get to health facilities so that I can optimize access to health care.

As a ministry of health data administrator, I want to know the geographic coordinates of health facilities so that I can perform a spatial analysis.

As a PATH health data administrator, I want to know where the operational clinics are so that I can plan a vaccination rollout campaign.


Collating these stories from users of the platform for different persona’s in the healthcare environment provides us with an understanding  of what problems need to be solved and what data are needed to solve them.

### Deconstructing the user stories

When we deconstruct user stories, we can understand what kind of information is needed to support the story. Taking our examples above we can see:

Who | What | Why
------------ | ------------- | -------------
Expectant mother | Emergency care | plan for potential complications during childbirth
Ministry of Health data administrator | how long it takes citizens to get to health facilities | optimize access to health care
Ministry of Health data administrator | know the geographic coordinates of health facilities | perform a spatial analysis
PATH health data administrator | know where the operational clinics are | plan a vaccination rollout campaign

In 2018 the Healthsites project decided to switch to a data model built almost entirely upon the OpenStreetMap.org (OSM) platform. As well as leveraging the power of the world’s most amazing open data project, this approach also introduces constraints in the design of our platform and how we can mobilise data to meet the needs of our users that emerge through their stories. The constraints are the normative guidelines that the OSM project places on the capture of data for any feature (healthcare or otherwise). For example, it is difficult to introduce new concepts on the platform which is shy of ‘concept proliferation’, and considerable effort needs to be made to understand the existing concepts within the OSM tagging system. So, to meet the needs of people interested in healthcare data, we need to ‘map’ concepts. Taking the ‘what’ column from the above table, we can identify which attributes in the Healthistes schema are the most important to focus on.

No. | Key | Value | Description
------------ | ------------- | ------------- | -------------
1|amenity|clinic, doctors, hospital, dentist, pharmacy|For describing useful and important facilities for visitors and residents
2|healthcare|doctor, pharmacy, hospital, clinic, dentist, physiotherapist, alternative, laboratory, optometrist, rehabilitation, blood_donation, birthing_center|A key to tag all places that provide healthcare (are part of the healthcare sector)
3|healthcare:speciality|biology, blood_check, clinical_pathology, diagnostic_radiology, medical_physics, medical_engineering, radiology|A key to detail the special services provided by a healthcare facility. To be used in conjunction with the 'healthcare=*' tag. For example 'healthcare=laboratory', and 'healthcare:speciality=blood_check'
4|name|name of health facility|The primary tag used for naming an element
5|operator|name of operator|The operator tag is used to name a company, corporation, person or any other entity who is directly in charge of the current operation of a map object
6|source|source of data|Used to indicate the source of information (i.e. meta data) added to OpenStreetMap


# Complete


No|Key|Value|Description|1|amenity|clinic, doctors, hospital, dentist, pharmacy|For describing useful and important facilities for visitors and residents|2|healthcare|doctor, pharmacy, hospital, clinic, dentist, physiotherapist, alternative, laboratory, optometrist, rehabilitation, blood_donation, birthing_center|A key to tag all places that provide healthcare (are part of the healthcare sector)|

