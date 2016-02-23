# The X3 Frequently Asked Questions

## Can users set their own fake hosts? authserv's oset fakehost command requires oper access?

Fakehost is a feature designed to be used by network administrators/opers. Because it allows freeform setting of hosts, allowing users to use it would be dangerous and silly.  At this time, X3 does not have a 'hostserv' feature for users to choose from a list of fake host names. Such a thing could be created as a module but does not exist (yet?)

## How do I change who can use a command?

One of X3's most powerful features is the bind/modcmd commands in opserv. Using modcmd you can view and change the acess requirements (levels and flags) of any command. With you can create new commands or re-bind existing commands to other services or other command names. See help for more details.

## I'm an oper but X3 says I don't have access to ____?
Many channel-rights-override commands require you to explicitly turn on 'god mode'. To do this, /msg o3 god on
We do this to ensure that opers don't override channels without really meaning to. There is no excuse "I didn't know I didn't have access".  God on is the equivalent of putting on your badge and gun. It expires after a while or you can 'god off'.

## Can opers get special protection from kick/ban etc?

No.

## I really want my opers to be protected.

No.

## Why can't my opers get special privlidges?

Everything about X3 (and nefarious) is designed to minimize oper abuse and keep oper actions transparent and clear. This is why we require 'god on' for many channel-overriding commands. In this same vein, when opers are not carrying out special duties as called for, they are treated like normal people. No special rights. This is by design and one of our core principles.

## How do I use spamserv?

Simple answer is, don't. It is a very old module which has not been updated in forever. It's basic features are inherently flawed and it causes more damage than good. I'm not even sure it could be fixed easily if someone were to work on it.  As an alternative, we suggest putting checks in iauth.pl or equivelent for each ircd. It already supports looking up DNSbl's but could be expanded to support scanning etc. See the tools/ directory.

## Can I help you translate X3 to another language?

YES! there is a process for this where all the reply strings are dumped to a text file. Then you translate them to your language and send us the file. It would be really great to support more than just english. See the languages/ directory (especially languages/README.txt)

