## Husky

Husky has soooo many dependencies. Why is it so complicated? Why does it take forever to install? Why does it spam my terminal with marketing messages?

Instead:
* https://github.com/maxhoffmann/captain-git-hook (not maintained)
* Stick with Husky < 1.0 (obsolete)

## Config

Adds so friction and weird logging output. Very hard to write tests around different configs.

Instead: use environment variables

## Winston

Overly complicated, yet very hard to configure and expand. You'd think a logging framework this robust would give you a lot in exchange, but it doesn't!

Instead: use pino