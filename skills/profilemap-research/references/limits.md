A person can register 40 products from URLs or files in 24 hours across their workspaces; refusals name when it opens again.
Some stores cannot be read automatically; create_product_manually always works.
A daily spend cap protects the service; a refused start says when to try again.
Viewers in a team workspace can read but not create or start research.
This agent connection may be limited to some workspaces, blocked from spending, or given a daily credit limit by the person (get_account shows it).
A team's owners and admins can turn agents, or agents' credit use, off for the whole team (get_account shows team_rules); that comes before the person's own settings.
Calls that come too fast are refused with HTTP 429 and a Retry-After header (about 60 calls a minute per connection, 120 per person): wait that many seconds before the next call. An expired sign-in is refused with 401; refresh it and call again.
