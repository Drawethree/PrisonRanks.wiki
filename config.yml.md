```yaml
sql:
  host: localhost
  port: 3306
  database: dbName
  username: dbUser
  password: dbPass
settings:
  top-update-interval: 60
messages:
  rank_up: '&e&lRANKUP &8» &7Congratulations, you ranked up from %Rank-1% &7to %Rank-2%&7.'
  not_enough_money: '&e&lRANKUP &8» &7You don''t have enough money to rankup.'
  prestige_needed: '&e&lRANKUP &8» &7In order to continue to the next stage do &f/prestige&7.'
  prestige_up: '&e&lPRESTIGE &8» &7Congratulations, you prestiged up to &f%Prestige%'
  max_prestige: "&e&lPRESTIGE &8» &7Congratulations, you've max prestiged from &c%Prestige-1% &7to &c%Prestige-2%&7."
  not_enough_money_prestige: '&e&lPRESTIGE &8» &7You don''t have enough money to prestige. You need &a$%cost%'
  last_prestige: '&e&lPRESTIGE &8» &7You are at the last Prestige and have no more Prestiges.'
  not_last_rank: '&e&lPRESTIGE &8» &7You must be last rank to prestige.'
  top_format_prestige: "&f&l#%position%. &e%player% &8» &7%prestige% Prestige"
  top_spacer_line: "&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------"
  top_updating: "&c&lLeaderboard is currently updating..."
  prestige_set: "&e&lPRESTIGE &8» &7You have set %player%'s prestige to %amount%"
  prestige_add: "&e&lPRESTIGE &8» &7You have added %amount% prestige to %player%"
  prestige_remove: "&e&lPRESTIGE &8» &7You have removed %amount% prestige from %player%"
  top_unknown_player: "Unknown Player"
```