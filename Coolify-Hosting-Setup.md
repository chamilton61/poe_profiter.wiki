This is a brief incomplete description of how our coolify hosting setup works:

install coolify and associated things:

create project inside of coolify

add our github repo as a source

add backend as app in project using the github source we just set up, we'll need the base directory to be set to `/backend` also do all the work to set it up so it builds from the dockerfile.

do the same for our frontend except the base directory should be `/frontend`

set up a postgresql db as an application (not the docker image we have)

add postgresql db url as the environment variable `DATABASE_URL` to the backend app 

This should be the base setup done. Now we have to connect all these apps to our domain.


we're gonna use a cloudflare tunnel for the dns, here's a doc on how to make that happen:
https://coolify.io/docs/integrations/cloudflare/tunnels/overview

In addition to that we also need to do some port forwarding, since we're using cloudflare tunnels we don't have to forward all the ports, just 80.