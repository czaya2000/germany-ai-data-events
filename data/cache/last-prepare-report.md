# Prepare run report

- Date: 2026-12-11 (window 120 days), mode: daily
- Feed sources: 320/320 reachable (100%), 6 disabled
- Totals: fetched 2613, in-window German 898, after keyword filter 387, after dedupe 276, known 263, new 13, sent to Claude 13, deferred by cap 0
- Ledger: 1051 entries, 78 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 25 | 25 | 25 | 24 | 0 | 323 | ok |
| brainberg | noisy | 256 | 167 | 43 | 43 | 11 | 0 | 3250 | ok |
| hackevents-ai | noisy | 175 | 134 | 104 | 103 | 63 | 0 | 727 | ok |
| aieventlist-europe | curated | 166 | 18 | 18 | 18 | 7 | 0 | 1212 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1112 | ok |
| deutschlandki | curated | 50 | 12 | 12 | 12 | 12 | 0 | 447 | ok |
| devevents | noisy | 47 | 6 | 0 | 0 | 0 | 0 | 809 | ok |
| hackevents-data | noisy | 44 | 35 | 25 | 25 | 12 | 0 | 576 | ok |
| luma-berlin | noisy | 39 | 39 | 4 | 4 | 4 | 0 | 486 | ok |
| lmu | noisy | 20 | 10 | 0 | 0 | 0 | 0 | 1164 | ok |
| luma-munich | noisy | 17 | 17 | 0 | 0 | 0 | 0 | 617 | ok |
| aieventlist-berlin | curated | 17 | 9 | 9 | 9 | 2 | 0 | 1153 | ok |
| bwcon | noisy | 16 | 8 | 5 | 5 | 5 | 0 | 892 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 5017 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8092 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 847 | ok |
| aieventlist-munich | curated | 10 | 7 | 7 | 7 | 4 | 0 | 1813 | ok |
| gfw-warendorf | curated | 10 | 10 | 5 | 5 | 5 | 0 | 1710 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4004 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8440 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8163 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8171 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8345 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8153 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 6 | 0 | 0 | 0 | 0 | 8452 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8211 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8673 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8141 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8119 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8124 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8248 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8150 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8227 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8178 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8098 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8063 | ok |
| meetup:rust-berlin | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8068 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 3 | 3 | 3 | 3 | 0 | 7997 | ok |
| meetup:pycologne | noisy | 10 | 3 | 3 | 3 | 3 | 0 | 8050 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8241 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7978 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8206 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7906 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8125 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 3 | 3 | 3 | 3 | 0 | 8179 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8166 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 7916 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 7651 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8214 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 7920 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 0 | ok |
| luma-hamburg | noisy | 9 | 9 | 2 | 2 | 1 | 0 | 1384 | ok |
| meetup:startup-factory-boost-network | noisy | 9 | 8 | 0 | 0 | 0 | 0 | 8264 | ok |
| meetup:aibuildersclub | noisy | 8 | 8 | 8 | 8 | 8 | 0 | 8335 | ok |
| meetup:betreute-intelligenz | curated | 7 | 3 | 3 | 3 | 3 | 0 | 8283 | ok |
| luma-frankfurt | noisy | 7 | 7 | 0 | 0 | 0 | 0 | 1981 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8208 | ok |
| meetup:muenster-macht-agil | noisy | 6 | 6 | 0 | 0 | 0 | 0 | 8147 | ok |
| meetup:bliss-speaker-series | curated | 5 | 5 | 5 | 5 | 5 | 0 | 8100 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 2 | 2 | 2 | 2 | 0 | 8007 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 7688 | ok |
| aieventlist-frankfurt | curated | 4 | 1 | 1 | 1 | 1 | 0 | 2645 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 4 | 4 | 1 | 1 | 1 | 0 | 8111 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8085 | ok |
| meetup:ksug-in | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8002 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 3 | 0 | 0 | 0 | 0 | 8117 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 1 | 0 | 0 | 0 | 0 | 8056 | ok |
| meetup:code-for-munster | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8035 | ok |
| meetup:it-security-kassel | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8110 | ok |
| meetup:ai-agenten-frankfurt | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7960 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8097 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8268 | ok |
| mcml | curated | 2 | 2 | 2 | 2 | 2 | 0 | 764 | ok |
| hessian-ai | curated | 2 | 2 | 1 | 1 | 1 | 0 | 946 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 0 | 0 | 3531 | ok |
| aieventlist-stuttgart | curated | 2 | 2 | 2 | 2 | 1 | 0 | 4984 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:hannover-unity-meetup | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8059 | ok |
| meetup:wpmeetup-potsdam | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7941 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7701 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8057 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7952 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8089 | ok |
| meetup:nurnberg-aws-user-group | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8058 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:bitcoin-munich | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8132 | ok |
| meetup:pydata-berlin | curated | 1 | 1 | 1 | 1 | 1 | 0 | 706 | ok |
| meetup:munich-datageeks | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3314 | ok |
| meetup:ai-agents-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8029 | ok |
| meetup:ai-school-leipzig | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7989 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7981 | ok |
| meetup:fra_aws | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8165 | ok |
| meetup:tech-talk-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3010 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8012 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7503 | ok |
| meetup:main-valley | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8047 | ok |
| meetup:django-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8017 | ok |
| meetup:padagility | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7894 | ok |
| meetup:node-code-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8004 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8049 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7893 | ok |
| meetup:aws-user-group-bergstrasse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8012 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8055 | ok |
| meetup:azure-serverless-koln | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8054 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7690 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7368 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8050 | ok |
| meetup:docker-black-forest | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7831 | ok |
| meetup:ddd-muc | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8031 | ok |
| meetup:php-usergroup-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7905 | ok |
| meetup:aachen-maker-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7605 | ok |
| meetup:rethinking-ai-at-work | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7664 | ok |
| meetup:cologne-js | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7936 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8037 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8063 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7961 | ok |
| meetup:ki-klub-werder-havel | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8065 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7916 | ok |
| meetup:aws-user-group-mannheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7978 | ok |
| meetup:graphdb-dach | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7949 | ok |
| meetup:grafana-friends-nuremberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8008 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8051 | ok |
| meetup:dortmund-ai-beavers | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7977 | ok |
| meetup:aws-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8049 | ok |
| meetup:angular-ruhr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8060 | ok |
| meetup:green-software-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7946 | ok |
| meetup:elixir-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8033 | ok |
| meetup:munich-typo3-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8056 | ok |
| meetup:women-in-big-data-nrw | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8014 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8447 | ok |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:nextreality | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8001 | ok |
| meetup:frankfurter-it-freelancer-runde | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8050 | ok |
| meetup:microservices-meetup-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7928 | ok |
| meetup:agile-wednesday-hannover | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7992 | ok |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8081 | ok |
| meetup:kotlin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8008 | ok |
| meetup:gamedev-xr-meetup-thuringen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7973 | ok |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8057 | ok |
| meetup:agtech-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7959 | ok |
| meetup:hannover-gophers | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8625 | ok |
| meetup:hamburg-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8034 | ok |
| meetup:agile-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:data-science-regensburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7942 | ok |
| meetup:berlin-microsoft-azure-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8804 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8063 | ok |
| meetup:owasp_muenchen_stammtisch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:aws-usergroup-hannover | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7745 | ok |
| meetup:cocoaheads_ac | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7908 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8014 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7160 | ok |
| meetup:owasp-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:kotlin-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:seo-meetup-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:flutter-dach | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:cocoaheads-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:web-and-wine | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1239 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2171 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5243 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6208 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7203 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7455 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7890 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7140 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8129 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7933 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7862 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7639 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7784 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7930 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7867 | empty |
| meetup:awsughh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8039 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7915 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| aieventlist-cologne | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4377 | empty |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1064 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 687 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1560 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2513 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4615 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5504 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6070 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6468 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6975 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7496 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7868 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7949 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8120 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8083 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8089 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7902 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7912 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7716 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7807 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7731 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8039 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8036 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7990 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:scrum-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7837 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7970 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8053 | empty |
| meetup:frontend-meetup-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8037 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7839 | empty |
| meetup:owasp-cologne-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7881 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8123 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:tech-talk-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8072 | empty |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7899 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7868 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7916 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7841 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7894 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:tubingen-postgresql-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7878 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:cybersecurity-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8135 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7910 | empty |
| meetup:dortmund-aws-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7880 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:phpug-rhein-neckar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:berlinawsug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7856 | empty |
| meetup:tech-n-talk-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7674 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7946 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7734 | empty |
| meetup:aws-usergroup-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7946 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7896 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7822 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7968 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7785 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7818 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8062 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8040 | empty |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7902 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7942 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:claude-code-anonymous-bielefeld | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7922 | empty |
| meetup:it-freelancer-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7906 | empty |
| meetup:munchen-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8204 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7390 | empty |
| meetup:ai-beavers-kiel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |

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
| Berlin | 64 | 62 | 2 |
| Other Germany | 62 | 59 | 3 |
| Munich | 39 | 37 | 2 |
| Unknown | 36 | 36 | 0 |
| Hamburg | 34 | 33 | 1 |
| Cologne | 16 | 15 | 1 |
| Frankfurt | 14 | 10 | 4 |
| Stuttgart | 7 | 7 | 0 |
| Online (DE) | 4 | 4 | 0 |

Places inside "Other Germany" (after dedupe): Nuremberg 11, Leipzig 8, Hanover 7, Warendorf 6, Bremen 4, Regensburg 3, Dortmund 3, Kassel 2, Augsburg 2, Paderborn 2, Dresden 2, Mannheim 2, Erlangen 1, Freiburg 1, Halle 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1252 |
| keyword | 509 |
| window | 459 |
| long | 4 |
| excluded | 2 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 4 | AI Series: BIFOLD - Oliver Eberle | meetup:bliss-speaker-series, hackevents-ai, hackevents-data, brainberg |
| 4 | #12 - Quo Vadis AI School Leipzig? | meetup:ai-school-leipzig, hackevents-ai, brainberg, aieventlist-europe |
| 4 | Hackers Want In. The EU Wants Secure Products | aieventlist-munich, hackevents-ai, hackevents-data, brainberg |
| 3 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai |
| 3 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, aieventlist-berlin |
| 3 | AI Series: Anthropic - Pavel Izmailov | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 3 | Betreute Intelligenz in Erlangen bei Spirit Link (Newsflash + Barcamp) | meetup:betreute-intelligenz, brainberg, hackevents-ai |
| 3 | Vibe Coding Cologne / Let's learn AI assisted coding | meetup:pirateskills, hackevents-ai, brainberg |
| 3 | AI Agents in Action – Brunch & Build at Extrablatt, Bockenheimer Warte | meetup:ai-agenten-frankfurt, hackevents-ai, brainberg |

## Failed or empty sources

- meetup:pydata-hamburg: empty (0 items)
- meetup:ai-professionals-munich: empty (0 items)
- meetup:ibmpoweraiberlin: empty (0 items)
- meetup:data-ai-meetup-koln: empty (0 items)
- meetup:data-visualization-meetup-hamburg: empty (0 items)
- meetup:berlin-computer-vision-group: empty (0 items)
- meetup:berlin-women-in-machine-learning-and-data-science: empty (0 items)
- meetup:kaggle-berlin: empty (0 items)
- meetup:data-science-and-ai-frankfurt: empty (0 items)
- meetup:applydata-munich: empty (0 items)
- meetup:maikers-ai-community: empty (0 items)
- meetup:hamburg-data-science-meetup: empty (0 items)
- meetup:clickhouse-meetup-munich: empty (0 items)
- meetup:berlinai: empty (0 items)
- meetup:agentic-ai-frankfurt: empty (0 items)
- meetup:sovereign-ai-meetup-ulm: empty (0 items)
- meetup:ai-cloud-innovation-karlsruhe: empty (0 items)
- meetup:heidelberg-knowledge-graph-ai-hub: empty (0 items)
- meetup:munich-snowflake-data-cloud-meetup-group: empty (0 items)
- meetup:beads-berlin-ecosystem-for-analytics-and-data-systems: empty (0 items)
- meetup:pass-microsoft-data-platform-usergroup-rheinland: empty (0 items)
- meetup:awsughh: empty (0 items)
- meetup:ai-transformation-camp: empty (0 items)
- aieventlist-cologne: empty (0 items)
- startupcity-hamburg: empty (0 items, 24 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch
- WARNING meetup:pydata-hamburg: returned zero items after 7 days of items
- WARNING meetup:ai-professionals-munich: returned zero items after 7 days of items
- WARNING meetup:pydata-munchen: returned zero items after 7 days of items
- WARNING meetup:dortmund-aws-user-group: returned zero items after 7 days of items
- WARNING meetup:phpug-rhein-neckar: returned zero items after 7 days of items
- WARNING meetup:webwirtschaft: returned zero items after 7 days of items
- WARNING meetup:identibeer-karlsruhe: returned zero items after 7 days of items

## Meetup group discovery

- owasp-berlin: ICS ok
- frankfurt-am-main-kubernetes-meetup: ICS ok
- aws-user-group-dusseldorf: ICS ok
- kotlin-berlin: ICS ok
- seo-meetup-hamburg: ICS ok
- flutter-dach: ICS ok
- cocoaheads-berlin: ICS ok
- web-and-wine: ICS ok
- aws-sbg-at-paderborn-university-warburger-strasse-campus: ICS ok
- nurnberg-wordpress-meetup: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 296 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
