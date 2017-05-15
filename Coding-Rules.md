QMAILHOME vs. QMAILDIR

OMAILHOME have to be used as placeholder. It have to be replaced with the path defined in conf-home at build time. QMAILDIR have to be used as variable in scripts.

Example: in qmail-fixq.sh we have

    QMAILDIR=QMAILHOME
    ....


The variable QMAILDIR will be used here further.