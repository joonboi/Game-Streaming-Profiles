# Automatic uploads of profiles at no cost (proposal)

joonboi wants contributions to come from normal play, in RomM-On-Demand and in all apps that use it. Manual submissions
must also be possible. This document examines how to get those uploads into the repository, with no server that somebody
pays for or operates. joonboi plans to add the submission side to the engine. The Worker and the workflow here are one
option for joonboi to use, change or refuse.

## The steps

1. After a session, an app sends a small file: the layout ID, the part sizes and the reads, in the format of a profile,
   with `seen: 1`. A launch is a few hundred bytes to a few kilobytes.
2. A service accepts that file from anyone, without a login, and keeps it until a job uses it.
3. A job merges the uploads into the profiles, checks them and publishes the buckets.

Step 3 is free on GitHub. Actions minutes are free for public repositories, and Pages serves the buckets. Pages allows
1 GB for each site and has a soft limit of 100 GB of traffic each month. At a few kilobytes for each bucket, this is
millions of downloads. Step 2 is the difficult part. GitHub cannot accept a write without a token, and anyone can use a
token that is in an app.

## Options

### A. Pull requests only (no service)

The app exports the file of the session. A person attaches it to a pull request or an issue form. A workflow checks
and merges it.

- Cost: none. Work: reviews of pull requests, which can be automatic when the checks pass.
- Problem: few people will do this. joonboi does not want this as the main path. It stays as the manual path, for
  developers and for the first profiles.

### B. A Cloudflare Worker with a D1 queue (recommended)

The app sends its file to a Worker. The Worker checks the size, the shape and each value of the file. It calculates a
source value from the network address of the sender (refer to "Sources"), and then it discards the address. It limits
each source to 50 uploads each day, and it puts the file in a D1 table. Each day, a GitHub workflow reads the table
through the Cloudflare API, merges the uploads and opens a pull request. The usual checks control the result.

- Cost: the free plan allows 100,000 Worker requests each day. For D1, it allows 100,000 written rows and 5 million read
  rows each day, and 5 GB of storage. A free account has no card. When it goes above a limit, requests fail until the
  next day, and Cloudflare sends no bill. Apps keep an upload that failed and try again later.
- Work: one new Cloudflare account and a GitHub App for the pull requests. The secrets are in a GitHub environment that
  only the intake workflow can use ([ci.md](ci.md) has the steps). The working version of the Worker is 121 lines.
- Problem: Cloudflare sees the IP address of each upload. The Worker must not keep it, and the privacy notice must say
  so. If GSP grows past the free plan, the paid plan starts at $5 each month.
- Token scope: Cloudflare gives D1 permissions for the full account. A token cannot be limited to one database. GSP
  must thus use a Cloudflare account that holds only the GSP Worker and its database.
- Size: D1 refuses a query result of more than 50 MB. The workflow reads 500 uploads for each request, which is 32 MiB
  at most.

### C. Firebase Firestore, with direct writes from the apps

Apps write to a Firestore collection. Security rules allow only inserts, with a size limit. There is no server code. A
workflow exports and deletes the documents each day.

- Cost: the free Spark plan allows 20,000 document writes, 20,000 deletes and 50,000 reads each day, and 1 GiB of
  storage.
- Problem: a Google project to operate, and a lower daily limit than option B. The rules are the only protection from
  abuse, because no code can limit the rate.

### D. The GitHub account of each player

The app signs in with the GitHub device flow: the user types a short code on github.com. The app then opens the pull
request or an issue as that user.

- Cost: none. Each upload has an author who is responsible for it, and this makes bad uploads much more difficult.
- Problem: most players do not have an account, or will not connect it. It cannot be the main path. It is better than
  option A for expert users and developers.

### E. Free relays (ntfy.sh, Discord webhooks, webhook.site)

Apps send to a public topic or webhook. A workflow collects the messages.

- Not recommended. The services give no guarantee that they stay free or available. ntfy keeps public messages for
  about 12 hours, and anyone can read or send to a topic. Anyone can use a webhook URL that is in an app. joonboi
  mentioned that the PSBBN databases use webhook.site on a paid plan.

## Recommendation

Start with option A for the launch profiles made on a PC. They need no uploads. Build option B for automatic
contributions. Keep option D for users who want credit for their uploads. With option B, the repository stays the
single source of truth, and all published data gets the same checks as a pull request.

## Sources

A source is one sender. The Worker calculates its value as the first 8 bytes of SHA-256 over a secret salt, the number
of the 30-day period, and the network of the sender. The network is the IPv4 address, or the first 64 bits of an IPv6
address. Thus one sender keeps one value for the 30 days that an upload can wait, and a new IPv6 address in the same
/64 network does not make a new source.

These limits stay:

- When a period ends, the value changes. One player can thus count as two sources one time in each 30 days, if both
  sessions agree.
- Many providers give a home a /56 or a larger network. A person who changes between its /64 networks gets more
  sources.
- Whoever holds the salt can find an IPv4 address from its stored value with about 2^32 tries. The value is thus
  pseudonymous personal data, and the privacy notice must say so.

## What the intake does

The workflow runs each day. It uses the uploads as follows:

1. It drops a broken upload, an upload with more or less than one launch, and an upload that read 90% or more of a part
   of 256 MiB or more. Some emulator settings read the full image into memory before the game starts. A session with
   such a setting tells nothing about the order of the game.
2. When the part sizes of an upload do not match the profile, it drops the upload. An update or an add-on that the
   profile does not have yet adds a part.
3. It puts each upload into the variant whose launch agrees with it (95% or more, [format.md](format.md)). An upload
   that agrees with no variant waits. When an upload from a second source agrees with it, the two become a new variant.
   A launch from one source never goes into the repository.
4. The merged launch keeps each unit that at least half of the sessions read, of the sessions that got that far. A unit
   that the published launch does not have needs two sources. One source counts one time in each variant.
5. A new load needs two sources in the same run. A load from one source is dropped. This limit matters little until
   apps send loads.
6. When one layout fails, the workflow continues with the others.

Uploads that went into a pull request stay in D1, marked with its number, until the pull request is merged or closed.
Then the workflow deletes them. Only one intake pull request is open at a time. Dropped uploads are deleted at once. No
upload stays in D1 for more than 30 days.

A launch that the maintainers made on a PC goes out at once, through a normal pull request. Uploads cannot replace it.
An upload that does not agree with it becomes a new variant, and uploads that agree with it change it only by the
majority rule in step 4.

## Protection from bad uploads

A wrong profile cannot cause damage to the data of a player. In the worst case, an app downloads blocks that the game
does not need. When the app sees that the game reads other data, it stops the use of the profile. The checks are
necessary because the downloads use the bandwidth of the player and of the RomM server:

- Values: the Worker accepts only the fields of the format, and it checks each value. It refuses `variant` (the intake
  sets it) and more than 1,024 sequences or 4,096 `next` entries. Each count in `next` is 4 or less, so one session
  cannot set the `linear` score.
- Shape and limits: the checks in [format.md](format.md). Reads are in their parts, a launch is 1 GiB or less, and a file
  is 256 KiB or less.
- Agreement and sources: the rules in "What the intake does".
- Rate: each source can send 50 uploads each day. The Worker counts and stores in one statement, so two requests at the
  same time cannot pass the limit.

## Privacy

An upload contains the layout ID, the part sizes, the unit, the order of the units that the game read, and the order
of the loads. It contains no times, no device data, no emulator, no settings, no account and no file names. After the
Worker calculates the source value, it discards the address. The app must say this in plain words, and it must let
the player stop uploads.

## Open questions

- Who makes the new Cloudflare account, and who owns the GitHub App: joonboi, or a GitHub organisation for GSP?
- joonboi decided that uploads come from normal play. Which notice and which switch to stop uploads must the apps
  show? In the EU, an IP address is personal data, also when a service uses it for a short time only.
- How many sources must agree before GSP publishes a sequence from uploads: two, as here, or three?
- Which licence applies to the profiles and to the uploads? The repository is MIT. A profile holds no game data, but it
  can hold Redump and No-Intro names in `refs`. The upload notice must say that the player gives the data under that
  licence.
