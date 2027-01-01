# Prepare run report

- Date: 2027-01-01 (window 120 days), mode: daily
- Feed sources: 378/379 reachable (100%), 6 disabled
- Totals: fetched 2928, in-window German 1246, after keyword filter 605, after dedupe 415, known 413, new 2, sent to Claude 2, deferred by cap 0
- Ledger: 1198 entries, 2 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 29 | 29 | 28 | 17 | 0 | 162 | ok |
| brainberg | noisy | 324 | 235 | 76 | 75 | 19 | 0 | 4324 | ok |
| hackevents-ai | noisy | 246 | 210 | 168 | 166 | 106 | 0 | 795 | ok |
| aieventlist-europe | curated | 192 | 26 | 26 | 25 | 7 | 0 | 1146 | ok |
| deutschlandki | curated | 182 | 79 | 78 | 78 | 77 | 0 | 575 | ok |
| hackevents-data | noisy | 40 | 35 | 27 | 27 | 10 | 0 | 633 | ok |
| devevents | noisy | 38 | 7 | 0 | 0 | 0 | 0 | 93 | ok |
| luma-berlin | noisy | 37 | 37 | 4 | 4 | 4 | 0 | 326 | ok |
| confstech | noisy | 29 | 1 | 0 | 0 | 0 | 0 | 1087 | ok |
| aieventlist-berlin | curated | 24 | 14 | 13 | 12 | 3 | 0 | 1557 | ok |
| lmu | noisy | 20 | 15 | 1 | 1 | 1 | 0 | 907 | ok |
| bwcon | noisy | 20 | 10 | 6 | 6 | 6 | 0 | 940 | ok |
| luma-munich | noisy | 14 | 14 | 1 | 1 | 1 | 0 | 728 | ok |
| luma-hamburg | noisy | 12 | 12 | 3 | 3 | 3 | 0 | 1479 | ok |
| gfw-warendorf | curated | 12 | 12 | 5 | 5 | 5 | 0 | 1687 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4809 | ok |
| meetup:betreute-intelligenz | curated | 10 | 8 | 8 | 8 | 8 | 0 | 8212 | ok |
| meetup:ai-beavers | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8079 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 771 | ok |
| aieventlist-munich | curated | 10 | 6 | 6 | 6 | 2 | 0 | 1909 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4118 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8557 | ok |
| meetup:main-valley | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8157 | ok |
| meetup:startup-factory-boost-network | noisy | 10 | 9 | 0 | 0 | 0 | 0 | 8176 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8084 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8251 | ok |
| meetup:game-developers-berlin | noisy | 10 | 6 | 0 | 0 | 0 | 0 | 8306 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8302 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8108 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8334 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8169 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8355 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8135 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8053 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8093 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8200 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8171 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8101 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8209 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8135 | ok |
| meetup:rust-berlin | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8187 | ok |
| meetup:cologne-js | noisy | 10 | 5 | 4 | 4 | 4 | 0 | 7999 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7922 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8090 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8165 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8017 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8333 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8144 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8105 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8104 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 7952 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 9 | 0 | 0 | 0 | 0 | 8059 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8087 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8012 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8255 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8194 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8441 | ok |
| meetup:elab-makerspace | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8089 | ok |
| meetup:prenzlauer-berg-software-engineers | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8423 | ok |
| meetup:leipziger-bitcoin-stammtisch | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8234 | ok |
| meetup:berlin-nixos-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8094 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8193 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8191 | ok |
| meetup:ksug-in | noisy | 7 | 7 | 7 | 7 | 7 | 0 | 8519 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8122 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 6 | 6 | 2 | 2 | 2 | 0 | 8120 | ok |
| meetup:phpug-rhein-neckar | noisy | 6 | 2 | 0 | 0 | 0 | 0 | 7685 | ok |
| meetup:aibuildersclub | noisy | 6 | 6 | 6 | 6 | 6 | 0 | 8151 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:meetup-group-ovjmddnq | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 8067 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 8217 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 1 | 0 | 2721 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 4 | 4 | 4 | 4 | 0 | 7714 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8075 | ok |
| luma-frankfurt | noisy | 4 | 4 | 1 | 1 | 1 | 0 | 1991 | ok |
| meetup:muenster-macht-agil | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8069 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8373 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:ki-meetup-paderborn | noisy | 4 | 2 | 2 | 2 | 2 | 0 | 8084 | ok |
| mcml | curated | 3 | 3 | 2 | 2 | 2 | 0 | 748 | ok |
| aieventlist-hamburg | curated | 3 | 2 | 2 | 2 | 0 | 0 | 3689 | ok |
| aieventlist-cologne | curated | 3 | 3 | 3 | 3 | 2 | 0 | 4363 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 7858 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8335 | ok |
| meetup:cybersecurity-stuttgart | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8049 | ok |
| meetup:what-are-you-building | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 8040 | ok |
| meetup:cologne-ai-and-machine-learning-meetup | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 7922 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8109 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8004 | ok |
| aieventlist-stuttgart | curated | 2 | 2 | 2 | 2 | 0 | 0 | 5043 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7982 | ok |
| meetup:give-a-go | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7916 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8107 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7813 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7912 | ok |
| meetup:it-security-kassel | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:graphdb-dach | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 7894 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:bitcoin-munich | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8174 | ok |
| meetup:agentic-shift | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8030 | ok |
| meetup:meetup-group-pfvxoaqr | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8076 | ok |
| meetup:cynefin-community-berlin | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8049 | ok |
| meetup:ktt-ol | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7976 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8041 | ok |
| meetup:awsughh | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:wtm-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5351 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8062 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7459 | ok |
| meetup:hannover-unity-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:wpmeetup-potsdam | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7975 | ok |
| meetup:scrum-user-group-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7559 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7973 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8016 | ok |
| meetup:owasp-cologne-chapter | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7978 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8019 | ok |
| meetup:tech-talk-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7876 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:azure-serverless-koln | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8021 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7965 | ok |
| meetup:tubingen-postgresql-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7894 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8059 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8016 | ok |
| meetup:software-technology-meetup-pforzheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8104 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7899 | ok |
| meetup:aws-usergroup-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7794 | ok |
| meetup:rustcologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8064 | ok |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8057 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8062 | ok |
| meetup:claude-code-anonymous-bielefeld | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8038 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8107 | ok |
| meetup:munchen-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8071 | ok |
| meetup:berlin-microsoft-azure-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7977 | ok |
| meetup:ai-beavers-kiel | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8004 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8017 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8325 | ok |
| meetup:codecentric-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7677 | ok |
| meetup:cologne-rb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8287 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8019 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7996 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7761 | ok |
| meetup:owasp-hamburg-stammtisch | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8019 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:objektforumka | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8025 | ok |
| meetup:hamburger-ms-sql-server-usergroup-by-pass-deutschland-e-v | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7990 | ok |
| meetup:digitalwomennight | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8028 | ok |
| meetup:rosenheimer-new-work-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8005 | ok |
| meetup:nixos-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7577 | ok |
| meetup:aws-meetup-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:muenchen-aiot-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7929 | ok |
| meetup:openclaw-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7576 | ok |
| meetup:munchen-drupal-user-group-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:hamburg-hubspot-users-group-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7975 | ok |
| meetup:cppusergrouphamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7995 | ok |
| meetup:oose-events | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8179 | ok |
| meetup:pass-germany-regional-group-ruhrgebiet | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7971 | ok |
| meetup:agile-monday-nurnberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7976 | ok |
| meetup:strategy-circle | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7999 | ok |
| meetup:gdg-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8021 | ok |
| meetup:berlin-software-infrastructure-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7842 | ok |
| meetup:objektforum-koeln | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| meetup:niederbayern-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8059 | ok |
| meetup:vibe-coding-mit-deiner-stimme-und-ruckgrat | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7916 | ok |
| meetup:oracle-apex-jet-ords-gruppe-dresden-sachsen | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7740 | ok |
| meetup:kirby-cms-community-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7892 | ok |
| meetup:code-review | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7981 | ok |
| meetup:logisticstech-meetup-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7965 | ok |
| meetup:munich-software-craft-community | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8231 | ok |
| meetup:entra-user-group-germany | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8034 | ok |
| meetup:azure-infra-entra-id-suddeutschland | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7991 | ok |
| meetup:stuttgarter-ki-summit | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7878 | ok |
| meetup:stackit-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:heidelberg-artificial-intelligence-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7957 | ok |
| meetup:opensearch-project-munchen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7835 | ok |
| meetup:stuttgart-game-developer-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7985 | ok |
| meetup:pydata-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 205 | empty |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1163 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2156 | empty |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3161 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5134 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6174 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7155 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7327 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8035 | empty |
| meetup:ai-agenten-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:ai-agents-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7887 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7769 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:ai-school-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7877 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7822 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7806 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 920 | FAILED: not an iCalendar document |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 893 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 766 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1667 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2294 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3088 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4633 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6048 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6308 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7020 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7333 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7914 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8042 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7947 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7878 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7803 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7767 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:padagility | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7951 | empty |
| meetup:node-code-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7624 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:berlindroid | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7943 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7893 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8061 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7974 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7922 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7696 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7914 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:gdg-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7790 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7852 | empty |
| meetup:ddd-muc | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:php-usergroup-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:aachen-maker-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7723 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7917 | empty |
| meetup:rethinking-ai-at-work | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7610 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7440 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7826 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7849 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8040 | empty |
| meetup:health-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7836 | empty |
| meetup:ki-klub-werder-havel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8209 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7895 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7530 | empty |
| meetup:aws-user-group-mannheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7889 | empty |
| meetup:dortmund-ai-beavers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:angular-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:green-software-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:elixir-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8053 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7868 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7869 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:microservices-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7940 | empty |
| meetup:agile-wednesday-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:kotlin-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:gamedev-xr-meetup-thuringen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8046 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7964 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:agile-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7908 | empty |
| meetup:data-science-regensburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:owasp_muenchen_stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:aws-usergroup-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7831 | empty |
| meetup:cocoaheads_ac | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7913 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:flutter-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:cocoaheads-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:web-and-wine | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:mucplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:munich-rubyshift-ruby-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7810 | empty |
| meetup:ulm-k8s | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7714 | empty |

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
| Other Germany | 91 | 91 | 0 |
| Berlin | 75 | 75 | 0 |
| Hamburg | 69 | 68 | 1 |
| Munich | 52 | 52 | 0 |
| Unknown | 43 | 43 | 0 |
| Cologne | 36 | 36 | 0 |
| Frankfurt | 26 | 26 | 0 |
| Stuttgart | 18 | 18 | 0 |
| Online (DE) | 5 | 4 | 1 |

Places inside "Other Germany" (after dedupe): Nuremberg 13, Hanover 13, Leipzig 10, Münster 7, Warendorf 7, Dresden 5, Karlsruhe 4, Paderborn 4, Heidelberg 4, Mannheim 3, Bremen 3, Kassel 2, Regensburg 2, Dortmund 2, Bielefeld 2

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1191 |
| keyword | 634 |
| window | 485 |
| excluded | 7 |
| long | 6 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 7 | Agentiq World & Chatbot Summit Berlin 2027 | deutschlandki, agentconfs, aieventlist-berlin, aieventlist-europe |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai, brainberg, aieventlist-berlin |
| 5 | Graphtron: Physical AI Hackathon Berlin | meetup:berlin-microsoft-azure-meetup, meetup:graphdb-dach, hackevents-ai, hackevents-data, brainberg |
| 4 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, brainberg, aieventlist-berlin |
| 4 | Agentic Coding Meetup Hamburg #10 @ WPS | luma-hamburg, hackevents-ai, aieventlist-hamburg, aieventlist-europe |
| 4 | CDAO Germany 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data |
| 4 | PyCon DE 2027 | deutschlandki, agentconfs, hackevents-ai, brainberg |
| 4 | AI Agents Summit 2027 | deutschlandki, hackevents-ai, aieventlist-berlin, aieventlist-europe |
| 4 | AI Agents Hackathon 2027 | deutschlandki, agentconfs, aieventlist-hamburg, brainberg |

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

## Notes

- Ledger/ health/ cache files written; elapsed 354 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
