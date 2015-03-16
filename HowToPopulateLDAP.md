Here is how to populate the LDAP to make it usable with the sample configuration described in HowToConfigurePostfix

### domain ###

Here the typical internet domain _example.com_

```
# example.com.root.dn
dn: dc=example.com,dc=root,dc=dn
dc: example.com
objectClass: top
objectClass: domain
```

### mailbox ###

An email address _gfidente@example.com_

```
# gfidente, people, example.com.root.dn
dn: uid=gfidente,ou=people,dc=example.com,dc=root,dc=dn
mailMessageStore: example.com/gfidente@example.com/Maildir/
givenName: Giulio
sn: Fidente
mail: gfidente@example.com
objectClass: top
objectClass: inetorgperson
objectClass: organizationalperson
objectClass: mailrecipient
objectClass: person
uid: gfidente
cn: Giulio Fidente
```

### list ###

The mailing list _news@example.com_ with two subscribed addresses (one is mine) and only one allowed submitter.

```
# news, groups, example.com.root.dn
dn: cn=news,ou=groups,dc=example.com,dc=root,dc=dn
mgrpDeliverTo: news@example.com
mgrpAllowedDomain: internals
objectClass: top
objectClass: mailgroup
cn: news
mgrpAllowedBroadcaster: email@foo.bar
mgrpRFC822MailMember: email@foo.bar
mgrpRFC822MailMember: gfidente@example.com
```

The **mgrpAllowedDomain** attribute contains the policy which MLAPD will use to define who are the authorized submitters for the list. The value **internals** is in fact a keyword, see [HowToDeployMLAPD](HowToDeployMLAPD.md)