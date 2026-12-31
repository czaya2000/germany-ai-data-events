# Prepare run report

- Date: 2026-12-31 (window 120 days), mode: daily
- Feed sources: 378/379 reachable (100%), 6 disabled
- Totals: fetched 3028, in-window German 1236, after keyword filter 604, after dedupe 414, known 404, new 10, sent to Claude 10, deferred by cap 0
- Ledger: 1172 entries, 4 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 29 | 29 | 28 | 17 | 0 | 249 | ok |
| brainberg | noisy | 324 | 235 | 76 | 75 | 19 | 0 | 3995 | ok |
| hackevents-ai | noisy | 244 | 208 | 166 | 164 | 105 | 0 | 947 | ok |
| aieventlist-europe | curated | 192 | 26 | 26 | 25 | 7 | 0 | 1255 | ok |
| deutschlandki | curated | 182 | 79 | 78 | 78 | 77 | 0 | 558 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1082 | ok |
| hackevents-data | noisy | 40 | 35 | 27 | 27 | 10 | 0 | 340 | ok |
| devevents | noisy | 37 | 5 | 1 | 1 | 0 | 0 | 178 | ok |
| luma-berlin | noisy | 35 | 35 | 4 | 4 | 4 | 0 | 295 | ok |
| aieventlist-berlin | curated | 24 | 14 | 13 | 12 | 3 | 0 | 1360 | ok |
| lmu | noisy | 20 | 14 | 1 | 1 | 1 | 0 | 1067 | ok |
| bwcon | noisy | 20 | 10 | 6 | 6 | 6 | 0 | 953 | ok |
| luma-munich | noisy | 12 | 12 | 1 | 1 | 1 | 0 | 770 | ok |
| gfw-warendorf | curated | 12 | 12 | 5 | 5 | 5 | 0 | 1860 | ok |
| luma-hamburg | noisy | 11 | 11 | 3 | 3 | 3 | 0 | 1389 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4921 | ok |
| meetup:betreute-intelligenz | curated | 10 | 8 | 8 | 8 | 8 | 0 | 8432 | ok |
| meetup:ai-beavers | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8064 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 1204 | ok |
| aieventlist-munich | curated | 10 | 6 | 6 | 6 | 2 | 0 | 1780 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4112 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8550 | ok |
| meetup:main-valley | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8256 | ok |
| meetup:startup-factory-boost-network | noisy | 10 | 9 | 0 | 0 | 0 | 0 | 8264 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8240 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8263 | ok |
| meetup:game-developers-berlin | noisy | 10 | 6 | 0 | 0 | 0 | 0 | 8255 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8061 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8106 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8425 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8158 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8389 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8418 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8260 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8185 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8192 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8092 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8129 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7940 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8028 | ok |
| meetup:rust-berlin | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8223 | ok |
| meetup:cologne-js | noisy | 10 | 5 | 4 | 4 | 4 | 0 | 8021 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7992 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8004 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8106 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7946 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8104 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8158 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8146 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 7954 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7988 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 9 | 0 | 0 | 0 | 0 | 8087 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8145 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8111 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8117 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8229 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8522 | ok |
| meetup:elab-makerspace | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8182 | ok |
| meetup:prenzlauer-berg-software-engineers | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8324 | ok |
| meetup:leipziger-bitcoin-stammtisch | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8074 | ok |
| meetup:berlin-nixos-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8121 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8115 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8414 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8289 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 6 | 6 | 2 | 2 | 2 | 0 | 8081 | ok |
| meetup:phpug-rhein-neckar | noisy | 6 | 2 | 0 | 0 | 0 | 0 | 8087 | ok |
| meetup:ksug-in | noisy | 6 | 6 | 6 | 6 | 6 | 0 | 8140 | ok |
| meetup:aibuildersclub | noisy | 6 | 6 | 6 | 6 | 6 | 0 | 8118 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 7978 | ok |
| meetup:meetup-group-ovjmddnq | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 8216 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 1 | 0 | 2601 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 4 | 4 | 4 | 4 | 0 | 7679 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8258 | ok |
| luma-frankfurt | noisy | 4 | 4 | 1 | 1 | 1 | 0 | 2011 | ok |
| meetup:muenster-macht-agil | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8150 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8062 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:ki-meetup-paderborn | noisy | 4 | 2 | 2 | 2 | 2 | 0 | 8039 | ok |
| mcml | curated | 3 | 3 | 2 | 2 | 2 | 0 | 683 | ok |
| aieventlist-hamburg | curated | 3 | 2 | 2 | 2 | 0 | 0 | 3548 | ok |
| aieventlist-cologne | curated | 3 | 3 | 3 | 3 | 2 | 0 | 4345 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 7808 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8133 | ok |
| meetup:cybersecurity-stuttgart | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 7855 | ok |
| meetup:what-are-you-building | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 8015 | ok |
| meetup:cologne-ai-and-machine-learning-meetup | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8121 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8096 | ok |
| aieventlist-stuttgart | curated | 2 | 2 | 2 | 2 | 0 | 0 | 4930 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8046 | ok |
| meetup:give-a-go | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7870 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8060 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7909 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:it-security-kassel | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7979 | ok |
| meetup:graphdb-dach | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 7850 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8028 | ok |
| meetup:bitcoin-munich | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8071 | ok |
| meetup:agentic-shift | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8185 | ok |
| meetup:meetup-group-pfvxoaqr | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8085 | ok |
| meetup:cynefin-community-berlin | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8119 | ok |
| meetup:ktt-ol | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8053 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8032 | ok |
| meetup:awsughh | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8224 | ok |
| meetup:wtm-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5446 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7469 | ok |
| meetup:hannover-unity-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7818 | ok |
| meetup:wpmeetup-potsdam | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7961 | ok |
| meetup:scrum-user-group-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7865 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8022 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:owasp-cologne-chapter | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7893 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8057 | ok |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:tech-talk-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7910 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7975 | ok |
| meetup:azure-serverless-koln | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8085 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7976 | ok |
| meetup:tubingen-postgresql-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8077 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7880 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8050 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8157 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7947 | ok |
| meetup:software-technology-meetup-pforzheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8103 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8037 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7839 | ok |
| meetup:aws-usergroup-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7994 | ok |
| meetup:rustcologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8010 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8017 | ok |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7960 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:claude-code-anonymous-bielefeld | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8064 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7995 | ok |
| meetup:munchen-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:berlin-microsoft-azure-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7895 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:ai-beavers-kiel | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8117 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8046 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7889 | ok |
| meetup:codecentric-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:cologne-rb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8037 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8020 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7892 | ok |
| meetup:owasp-hamburg-stammtisch | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8016 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8025 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8022 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8021 | ok |
| meetup:objektforumka | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7974 | ok |
| meetup:hamburger-ms-sql-server-usergroup-by-pass-deutschland-e-v | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8014 | ok |
| meetup:digitalwomennight | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8204 | ok |
| meetup:rosenheimer-new-work-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8028 | ok |
| meetup:nixos-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7464 | ok |
| meetup:aws-meetup-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:muenchen-aiot-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7813 | ok |
| meetup:openclaw-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7725 | ok |
| meetup:munchen-drupal-user-group-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7952 | ok |
| meetup:hamburg-hubspot-users-group-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7749 | ok |
| meetup:cppusergrouphamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7957 | ok |
| meetup:oose-events | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8016 | ok |
| meetup:pass-germany-regional-group-ruhrgebiet | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7983 | ok |
| meetup:agile-monday-nurnberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7886 | ok |
| meetup:strategy-circle | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8026 | ok |
| meetup:gdg-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8030 | ok |
| meetup:berlin-software-infrastructure-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7981 | ok |
| meetup:objektforum-koeln | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7972 | ok |
| meetup:niederbayern-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7942 | ok |
| meetup:vibe-coding-mit-deiner-stimme-und-ruckgrat | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7870 | ok |
| meetup:oracle-apex-jet-ords-gruppe-dresden-sachsen | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7916 | ok |
| meetup:kirby-cms-community-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7898 | ok |
| meetup:code-review | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8019 | ok |
| meetup:logisticstech-meetup-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7966 | ok |
| meetup:munich-software-craft-community | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8067 | ok |
| meetup:entra-user-group-germany | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7975 | ok |
| meetup:azure-infra-entra-id-suddeutschland | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7982 | ok |
| meetup:stuttgarter-ki-summit | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:stackit-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:heidelberg-artificial-intelligence-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:opensearch-project-munchen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:stuttgart-game-developer-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:pydata-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 479 | empty |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1143 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2134 | empty |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3201 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5206 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6178 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7153 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7659 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7934 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7215 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:ai-agenten-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7974 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:ai-agents-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7696 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7571 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7749 | empty |
| meetup:ai-school-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8107 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7808 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7781 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 1002 | FAILED: not an iCalendar document |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 988 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 695 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1743 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2379 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3042 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4405 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5886 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6224 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7000 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7373 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7886 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8127 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7912 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8159 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8046 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7763 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7736 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7720 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8168 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7893 | empty |
| meetup:padagility | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7837 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:node-code-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7852 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:berlindroid | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8039 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7896 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8070 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7921 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7591 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7908 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7569 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7874 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8146 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8084 | empty |
| meetup:gdg-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8063 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7916 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7719 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7794 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7812 | empty |
| meetup:ddd-muc | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8125 | empty |
| meetup:php-usergroup-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8070 | empty |
| meetup:aachen-maker-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7870 | empty |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7724 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7940 | empty |
| meetup:rethinking-ai-at-work | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7601 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7834 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7735 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7825 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8182 | empty |
| meetup:health-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7917 | empty |
| meetup:ki-klub-werder-havel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7803 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7880 | empty |
| meetup:aws-user-group-mannheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8138 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7854 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7849 | empty |
| meetup:dortmund-ai-beavers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:angular-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8036 | empty |
| meetup:green-software-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8037 | empty |
| meetup:elixir-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7952 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7887 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7890 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8154 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8036 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8038 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7869 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:microservices-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7936 | empty |
| meetup:agile-wednesday-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:kotlin-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:gamedev-xr-meetup-thuringen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8102 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7931 | empty |
| meetup:agile-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:data-science-regensburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:owasp_muenchen_stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:aws-usergroup-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7766 | empty |
| meetup:cocoaheads_ac | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7870 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:flutter-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:cocoaheads-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:web-and-wine | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7942 | empty |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:mucplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:munich-rubyshift-ruby-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7795 | empty |
| meetup:ulm-k8s | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| scrape:allai | not due |  |  | slot day 1 |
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
| scrape:techquartier | skipped |  |  | js: true (Playwright arrives later) |
| scrape:startup-region-stuttgart | deferred |  |  | cap of 4 pages per run |
| scrape:it-region-stuttgart | deferred |  |  | cap of 4 pages per run |
| scrape:aitinkerers-berlin | deferred |  |  | cap of 4 pages per run |
| scrape:aitinkerers-munich | deferred |  |  | cap of 4 pages per run |
| scrape:aitinkerers-hamburg | deferred |  |  | cap of 4 pages per run |
| scrape:unternehmertum | unchanged | 1567 | 1 | page text hash unchanged |
| scrape:nextmedia-hamburg | unchanged | 1505 | 0 | page text hash unchanged |
| scrape:starthub-hessen | ready | 6583 | 22 |  |
| scrape:startplatz | ready | 19129 | 106 |  |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Other Germany | 91 | 89 | 2 |
| Berlin | 76 | 72 | 4 |
| Hamburg | 67 | 67 | 0 |
| Munich | 52 | 52 | 0 |
| Unknown | 44 | 41 | 3 |
| Cologne | 36 | 36 | 0 |
| Frankfurt | 26 | 26 | 0 |
| Stuttgart | 18 | 17 | 1 |
| Online (DE) | 4 | 4 | 0 |

Places inside "Other Germany" (after dedupe): Nuremberg 13, Hanover 13, Leipzig 10, Münster 7, Warendorf 7, Dresden 5, Karlsruhe 4, Paderborn 4, Heidelberg 4, Mannheim 3, Bremen 3, Kassel 2, Regensburg 2, Dortmund 2, Bielefeld 2

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1286 |
| keyword | 626 |
| window | 500 |
| excluded | 6 |
| long | 6 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 7 | Agentiq World & Chatbot Summit Berlin 2027 | deutschlandki, agentconfs, aieventlist-berlin, aieventlist-europe |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai, brainberg, aieventlist-berlin |
| 5 | Graphtron: Physical AI Hackathon Berlin | meetup:berlin-microsoft-azure-meetup, meetup:graphdb-dach, hackevents-ai, hackevents-data, brainberg |
| 4 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, brainberg, aieventlist-berlin |
| 4 | Semantische Erosion: Wie KI-Assistenten Domänen verwässern – DDD als Ausweg | meetup:jug-hamburg, devevents, hackevents-ai, brainberg |
| 4 | Agentic Coding Meetup Hamburg #10 @ WPS | luma-hamburg, hackevents-ai, aieventlist-hamburg, aieventlist-europe |
| 4 | CDAO Germany 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data |
| 4 | PyCon DE 2027 | deutschlandki, agentconfs, hackevents-ai, brainberg |
| 4 | AI Agents Summit 2027 | deutschlandki, hackevents-ai, aieventlist-berlin, aieventlist-europe |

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
- startupcity-hamburg: empty (0 items, 12 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch
- WARNING meetup:berlindroid: returned zero items after 7 days of items

## Meetup group discovery

- ktt-ol: ICS ok
- stuttgarter-ki-summit: ICS ok
- stackit-user-group: ICS ok
- heidelberg-artificial-intelligence-meetup: ICS ok
- opensearch-project-munchen: ICS ok
- stuttgart-game-developer-meetup: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 361 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
