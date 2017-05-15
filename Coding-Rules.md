QMAILHOME vs. QMAILDIR

OMAILHOME have to be used as placeholder. It have to be replaced with the path defined in conf-home at build time. QMAILDIR have to be used as variable in scripts.

Example: in fixq.sh we have

```QMAILDIR=QMAILHOME```
```....```

After the build the executable looks:
```#!/bin/sh```
```# WARNING: This file was auto-generated. Do not edit!```

```QMAILDIR=/usr/local/qmail```

The variable QMAILDIR will be used here further.