# Prepare run report

- Date: 2026-12-25 (window 120 days), mode: daily
- Feed sources: 369/370 reachable (100%), 6 disabled
- Totals: fetched 2752, in-window German 1034, after keyword filter 475, after dedupe 334, known 325, new 9, sent to Claude 9, deferred by cap 0
- Ledger: 1022 entries, 45 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 27 | 27 | 27 | 24 | 0 | 234 | ok |
| brainberg | noisy | 286 | 197 | 60 | 60 | 17 | 0 | 2823 | ok |
| hackevents-ai | noisy | 227 | 186 | 146 | 144 | 98 | 0 | 582 | ok |
| aieventlist-europe | curated | 183 | 23 | 23 | 23 | 8 | 0 | 1234 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1085 | ok |
| deutschlandki | curated | 50 | 19 | 19 | 19 | 19 | 0 | 752 | ok |
| hackevents-data | noisy | 39 | 31 | 24 | 24 | 9 | 0 | 593 | ok |
| devevents | noisy | 37 | 3 | 1 | 1 | 0 | 0 | 445 | ok |
| luma-berlin | noisy | 30 | 30 | 3 | 3 | 3 | 0 | 293 | ok |
| aieventlist-berlin | curated | 22 | 13 | 12 | 12 | 5 | 0 | 1399 | ok |
| lmu | noisy | 20 | 14 | 1 | 1 | 1 | 0 | 1066 | ok |
| bwcon | noisy | 19 | 9 | 5 | 5 | 5 | 0 | 950 | ok |
| luma-munich | noisy | 11 | 11 | 1 | 1 | 1 | 0 | 816 | ok |
| gfw-warendorf | curated | 11 | 11 | 5 | 5 | 5 | 0 | 1611 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4794 | ok |
| meetup:betreute-intelligenz | curated | 10 | 8 | 8 | 8 | 8 | 0 | 8146 | ok |
| meetup:ai-beavers | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8097 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 821 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4191 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8447 | ok |
| meetup:startup-factory-boost-network | noisy | 10 | 9 | 0 | 0 | 0 | 0 | 8210 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8273 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8312 | ok |
| meetup:game-developers-berlin | noisy | 10 | 6 | 0 | 0 | 0 | 0 | 8186 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8059 | ok |
| meetup:uxchange | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8129 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8348 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8193 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8084 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8134 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7977 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8101 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8383 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8181 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7899 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8371 | ok |
| meetup:rust-berlin | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8356 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7789 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8148 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8117 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7939 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8025 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8055 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8131 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8317 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8038 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8010 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8112 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8250 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8482 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8129 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8216 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8375 | ok |
| meetup:elab-makerspace | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8167 | ok |
| meetup:prenzlauer-berg-software-engineers | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8525 | ok |
| meetup:leipziger-bitcoin-stammtisch | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8050 | ok |
| meetup:berlin-nixos-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 0 | ok |
| aieventlist-munich | curated | 9 | 6 | 6 | 6 | 2 | 0 | 1586 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 9 | 3 | 0 | 0 | 0 | 0 | 8109 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8334 | ok |
| luma-hamburg | noisy | 7 | 7 | 2 | 2 | 2 | 0 | 1285 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8193 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 6 | 6 | 2 | 2 | 2 | 0 | 8050 | ok |
| meetup:phpug-rhein-neckar | noisy | 6 | 1 | 0 | 0 | 0 | 0 | 8051 | ok |
| meetup:aibuildersclub | noisy | 6 | 6 | 6 | 6 | 6 | 0 | 8215 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 7956 | ok |
| meetup:meetup-group-ovjmddnq | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 8101 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 2 | 2 | 2 | 2 | 0 | 8201 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 1 | 0 | 2502 | ok |
| meetup:muenster-macht-agil | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 8107 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 7749 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8102 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8031 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8163 | ok |
| meetup:ki-meetup-paderborn | noisy | 4 | 2 | 2 | 2 | 2 | 0 | 8144 | ok |
| luma-frankfurt | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 1994 | ok |
| mcml | curated | 3 | 3 | 2 | 2 | 2 | 0 | 762 | ok |
| aieventlist-hamburg | curated | 3 | 2 | 2 | 2 | 0 | 0 | 3413 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8040 | ok |
| meetup:cybersecurity-stuttgart | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:ksug-in | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 7975 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8076 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8063 | ok |
| aieventlist-cologne | curated | 2 | 2 | 2 | 2 | 2 | 0 | 4253 | ok |
| aieventlist-stuttgart | curated | 2 | 1 | 1 | 1 | 0 | 0 | 4932 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8048 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7845 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8076 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8038 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7981 | ok |
| meetup:it-security-kassel | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7908 | ok |
| meetup:graphdb-dach | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7901 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:what-are-you-building | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8041 | ok |
| meetup:agentic-shift | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8049 | ok |
| meetup:cynefin-community-berlin | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8060 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8088 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:awsughh | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8010 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8054 | ok |
| meetup:hannover-unity-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7977 | ok |
| meetup:wpmeetup-potsdam | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7952 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7944 | ok |
| meetup:scrum-user-group-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7961 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8013 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7815 | ok |
| meetup:owasp-cologne-chapter | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7916 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8069 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8003 | ok |
| meetup:tech-talk-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7915 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8016 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:tubingen-postgresql-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7882 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8017 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8055 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8136 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7971 | ok |
| meetup:cologne-js | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7627 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8046 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7986 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7911 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7991 | ok |
| meetup:bitcoin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8122 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8013 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8069 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8006 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:codecentric-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7988 | ok |
| meetup:cologne-rb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7952 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7999 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8006 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7957 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8052 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:objektforumka | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7971 | ok |
| meetup:hamburger-ms-sql-server-usergroup-by-pass-deutschland-e-v | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8032 | ok |
| meetup:digitalwomennight | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8083 | ok |
| meetup:rosenheimer-new-work-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8078 | ok |
| meetup:nixos-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7584 | ok |
| meetup:aws-meetup-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8049 | ok |
| meetup:muenchen-aiot-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7833 | ok |
| meetup:openclaw-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7485 | ok |
| meetup:munchen-drupal-user-group-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7973 | ok |
| meetup:hamburg-hubspot-users-group-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7935 | ok |
| meetup:cppusergrouphamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8343 | ok |
| meetup:oose-events | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8042 | ok |
| meetup:pass-germany-regional-group-ruhrgebiet | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7940 | ok |
| meetup:agile-monday-nurnberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8270 | ok |
| meetup:meetup-group-pfvxoaqr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7954 | ok |
| meetup:strategy-circle | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7978 | ok |
| meetup:gdg-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7560 | ok |
| meetup:berlin-software-infrastructure-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:objektforum-koeln | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7980 | ok |
| meetup:niederbayern-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7674 | ok |
| meetup:vibe-coding-mit-deiner-stimme-und-ruckgrat | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7898 | ok |
| meetup:oracle-apex-jet-ords-gruppe-dresden-sachsen | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7917 | ok |
| meetup:kirby-cms-community-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:code-review | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:logisticstech-meetup-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:munich-software-craft-community | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:pydata-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 324 | empty |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1136 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2112 | empty |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3160 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5123 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6117 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7161 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7810 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7334 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:ai-agenten-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:ai-agents-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7886 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7857 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7792 | empty |
| meetup:ai-school-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7961 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8032 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7869 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7821 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7825 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 813 | FAILED: not an iCalendar document |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 840 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 827 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1788 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2727 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3143 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5003 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5762 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6003 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6732 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7007 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7743 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7829 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:jug-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7550 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:main-valley | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8045 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7773 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7735 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7755 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7952 | empty |
| meetup:padagility | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8079 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:node-code-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7863 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8195 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7921 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7941 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7863 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8211 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:godot-stammtisch-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:azure-serverless-koln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7592 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7942 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:gdg-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7908 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7819 | empty |
| meetup:ddd-muc | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:php-usergroup-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:aachen-maker-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7919 | empty |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7676 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8042 | empty |
| meetup:rethinking-ai-at-work | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7637 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7884 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7741 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:health-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:ki-klub-werder-havel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:aws-user-group-mannheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:aws-usergroup-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7841 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:the-test-tribe-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7657 | empty |
| meetup:dortmund-ai-beavers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:angular-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:green-software-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7948 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:elixir-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7861 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8040 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7796 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8060 | empty |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8054 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7990 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:microservices-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7852 | empty |
| meetup:agile-wednesday-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:kotlin-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:gamedev-xr-meetup-thuringen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:claude-code-anonymous-bielefeld | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:munchen-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8059 | empty |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8059 | empty |
| meetup:agile-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:data-science-regensburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:berlin-microsoft-azure-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8049 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:ai-beavers-kiel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7929 | empty |
| meetup:owasp_muenchen_stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:aws-usergroup-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7642 | empty |
| meetup:cocoaheads_ac | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7441 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8110 | empty |
| meetup:flutter-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:cocoaheads-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:web-and-wine | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:mucplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:owasp-hamburg-stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:munich-rubyshift-ruby-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7808 | empty |
| meetup:ulm-k8s | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| scrape:frankeundschwarz | not due |  |  | slot day 1 |
| scrape:eventseye | not due |  |  | slot day 1 |
| scrape:conferenceindex | not due |  |  | slot day 1 |
| scrape:ki-verband-community | skipped |  |  | js: true (Playwright arrives later) |
| scrape:ki-verband-events | not due |  |  | slot day 1 |
| scrape:bitkom | not due |  |  | slot day 1 |
| scrape:bifold | not due |  |  | slot day 2 |
| scrape:cyber-valley | skipped |  |  | js: true (Playwright arrives later) |
| scrape:lamarr | not due |  |  | slot day 2 |
| scrape:scads | skipped |  |  | js: true (Playwright arrives later) |
| scrape:appliedai | not due |  |  | slot day 2 |
| scrape:ellis | not due |  |  | slot day 2 |
| scrape:ellis-tuebingen | not due |  |  | slot day 2 |
| scrape:tum-mdsi | not due |  |  | slot day 2 |
| scrape:tu-berlin | not due |  |  | slot day 3 |
| scrape:hpi | not due |  |  | slot day 3 |
| scrape:kit | not due |  |  | slot day 3 |
| scrape:helmholtz-ai | not due |  |  | slot day 3 |
| scrape:fraunhofer | not due |  |  | slot day 3 |
| scrape:gi | not due |  |  | slot day 3 |
| scrape:gi-fb-ki | not due |  |  | slot day 3 |
| scrape:mpg | skipped |  |  | js: true (Playwright arrives later) |
| scrape:ai-hub-lmu | not due |  |  | slot day 3 |
| scrape:unternehmertum | not due |  |  | slot day 4 |
| scrape:nextmedia-hamburg | not due |  |  | slot day 4 |
| scrape:techquartier | skipped |  |  | js: true (Playwright arrives later) |
| scrape:starthub-hessen | not due |  |  | slot day 4 |
| scrape:startplatz | not due |  |  | slot day 4 |
| scrape:startup-region-stuttgart | not due |  |  | slot day 4 |
| scrape:it-region-stuttgart | not due |  |  | slot day 4 |
| scrape:aitinkerers-berlin | not due |  |  | slot day 4 |
| scrape:aitinkerers-munich | not due |  |  | slot day 4 |
| scrape:aitinkerers-hamburg | not due |  |  | slot day 4 |
| scrape:allai | FAILED |  |  | HTTP 403 |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Other Germany | 76 | 76 | 0 |
| Berlin | 61 | 55 | 6 |
| Hamburg | 61 | 59 | 2 |
| Munich | 46 | 46 | 0 |
| Unknown | 40 | 39 | 1 |
| Cologne | 21 | 21 | 0 |
| Frankfurt | 15 | 15 | 0 |
| Stuttgart | 12 | 12 | 0 |
| Online (DE) | 2 | 2 | 0 |

Places inside "Other Germany" (after dedupe): Nuremberg 13, Leipzig 10, Hanover 9, Warendorf 7, Münster 6, Paderborn 4, Karlsruhe 3, Mannheim 3, Dresden 3, Kassel 2, Regensburg 2, Dortmund 2, Heidelberg 2, Bremen 2, Erlangen 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1256 |
| keyword | 554 |
| window | 456 |
| long | 6 |
| excluded | 5 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai, brainberg, aieventlist-berlin |
| 5 | Claude Meetup Januar | meetup:claude-meetup-frankfurt, hackevents-ai, brainberg, aieventlist-frankfurt, aieventlist-europe |
| 4 | Agentic Coding Meetup Hamburg #10 @ WPS | luma-hamburg, hackevents-ai, aieventlist-hamburg, aieventlist-europe |
| 4 | PyCon DE 2027 | deutschlandki, agentconfs, hackevents-ai, brainberg |
| 3 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, aieventlist-berlin |
| 3 | AI Series: Anthropic - Pavel Izmailov | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 3 | Betreute Intelligenz in Erlangen bei Spirit Link (Newsflash + Barcamp) | meetup:betreute-intelligenz, hackevents-ai, brainberg |
| 3 | Betreute Intelligenz am Vormittag (Freeflow) | meetup:betreute-intelligenz, hackevents-ai, brainberg |
| 3 | Vibe Coding Cologne / Let's learn AI assisted coding | meetup:pirateskills, hackevents-ai, brainberg |

## Failed or empty sources

- hessian-ai: FAILED (not an iCalendar document)
- meetup:pydata-berlin: empty (0 items)
- meetup:pydata-hamburg: empty (0 items)
- meetup:ai-professionals-munich: empty (0 items)
- meetup:munich-datageeks: empty (0 items)
- meetup:ibmpoweraiberlin: empty (0 items)
- meetup:data-ai-meetup-koln: empty (0 items)
- meetup:data-visualization-meetup-hamburg: empty (0 items)
- meetup:berlin-computer-vision-group: empty (0 items)
- meetup:berlin-women-in-machine-learning-and-data-science: empty (0 items)
- meetup:kaggle-berlin: empty (0 items)
- meetup:data-science-and-ai-frankfurt: empty (0 items)
- meetup:applydata-munich: empty (0 items)
- meetup:maikers-ai-community: empty (0 items)
- meetup:ai-agenten-frankfurt: empty (0 items)
- meetup:hamburg-data-science-meetup: empty (0 items)
- meetup:clickhouse-meetup-munich: empty (0 items)
- meetup:berlinai: empty (0 items)
- meetup:ai-agents-munich: empty (0 items)
- meetup:agentic-ai-frankfurt: empty (0 items)
- meetup:sovereign-ai-meetup-ulm: empty (0 items)
- meetup:ai-school-leipzig: empty (0 items)
- meetup:ai-cloud-innovation-karlsruhe: empty (0 items)
- meetup:heidelberg-knowledge-graph-ai-hub: empty (0 items)
- meetup:munich-snowflake-data-cloud-meetup-group: empty (0 items)
- meetup:beads-berlin-ecosystem-for-analytics-and-data-systems: empty (0 items)
- meetup:pass-microsoft-data-platform-usergroup-rheinland: empty (0 items)
- meetup:fra_aws: empty (0 items)
- meetup:ai-transformation-camp: empty (0 items)
- startupcity-hamburg: empty (0 items, 13 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch

## Meetup group discovery

- berlin-nixos-meetup: ICS ok
- code-review: ICS ok
- logisticstech-meetup-hamburg: ICS ok
- munich-software-craft-community: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 345 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
