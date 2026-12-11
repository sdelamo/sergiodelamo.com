---
title: Google Maven Central mirror
summary: Google hosts a mirror of Maven Central on Google Cloud Storage, with buckets for the Americas, the EU and Asia Pacific.
date_published: 2026-12-11T10:30:05+01:00
keywords:maven,gradle
external_url: https://storage-download.googleapis.com/maven-central/index.html
---

# [%title]

[%summary]

The [mirror](https://storage-download.googleapis.com/maven-central/index.html) was [announced in November 2015](https://cloudplatform.googleblog.com/2015/11/faster-builds-for-Java-developers-with-Maven-Central-mirror.html). Jason van Zyl [wrote about it at Takari](http://takari.io/2015/10/28/google-maven-central.html). 

You can use it in Gradle with:

```kotlin
repositories {
    maven("https://maven-central.storage-download.googleapis.com/maven2/")
}
```
