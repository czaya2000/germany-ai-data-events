# Prepare run report

- Date: 2026-12-16 (window 120 days), mode: daily
- Feed sources: 334/335 reachable (100%), 6 disabled
- Totals: fetched 2605, in-window German 899, after keyword filter 401, after dedupe 288, known 261, new 27, sent to Claude 27, deferred by cap 0
- Ledger: 982 entries, 83 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 25 | 25 | 25 | 23 | 0 | 183 | ok |
| brainberg | noisy | 246 | 159 | 44 | 44 | 13 | 0 | 2383 | ok |
| hackevents-ai | noisy | 182 | 142 | 111 | 110 | 70 | 0 | 518 | ok |
| aieventlist-europe | curated | 175 | 20 | 20 | 20 | 8 | 0 | 648 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1050 | ok |
| deutschlandki | curated | 50 | 16 | 16 | 16 | 16 | 0 | 311 | ok |
| hackevents-data | noisy | 39 | 29 | 20 | 20 | 9 | 0 | 569 | ok |
| devevents | noisy | 38 | 5 | 2 | 2 | 0 | 0 | 355 | ok |
| luma-berlin | noisy | 32 | 32 | 5 | 5 | 5 | 0 | 282 | ok |
| lmu | noisy | 20 | 10 | 1 | 1 | 1 | 0 | 840 | ok |
| bwcon | noisy | 18 | 8 | 5 | 5 | 5 | 0 | 694 | ok |
| aieventlist-berlin | curated | 17 | 8 | 8 | 8 | 2 | 0 | 1016 | ok |
| luma-munich | noisy | 13 | 13 | 1 | 1 | 1 | 0 | 916 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4640 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8119 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 471 | ok |
| gfw-warendorf | curated | 10 | 10 | 5 | 5 | 5 | 0 | 1370 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4670 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8545 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 3 | 1 | 1 | 1 | 0 | 8192 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8257 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8295 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8200 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8243 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8369 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8154 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8401 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8155 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8279 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7881 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8110 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8096 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8240 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8231 | ok |
| meetup:rust-berlin | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8153 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7960 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8152 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8168 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7959 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 7952 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8180 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8167 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8008 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7934 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8191 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8254 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8186 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8166 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8212 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 0 | ok |
| aieventlist-munich | curated | 9 | 5 | 5 | 5 | 2 | 0 | 1941 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8141 | ok |
| meetup:startup-factory-boost-network | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 8138 | ok |
| meetup:betreute-intelligenz | curated | 7 | 3 | 3 | 3 | 3 | 0 | 8186 | ok |
| luma-hamburg | noisy | 7 | 7 | 1 | 1 | 0 | 0 | 1206 | ok |
| luma-frankfurt | noisy | 7 | 7 | 1 | 1 | 1 | 0 | 1963 | ok |
| meetup:aibuildersclub | noisy | 7 | 7 | 7 | 7 | 7 | 0 | 8378 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8225 | ok |
| meetup:muenster-macht-agil | noisy | 6 | 6 | 0 | 0 | 0 | 0 | 8163 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 7815 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 2 | 2 | 2 | 2 | 0 | 8177 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 1 | 0 | 2894 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 7679 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 5 | 5 | 2 | 2 | 2 | 0 | 8049 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8079 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8067 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8080 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8047 | ok |
| meetup:it-security-kassel | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8075 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8082 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8063 | ok |
| mcml | curated | 2 | 2 | 2 | 2 | 2 | 0 | 624 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 0 | 0 | 3848 | ok |
| aieventlist-cologne | curated | 2 | 2 | 2 | 2 | 2 | 0 | 4482 | ok |
| aieventlist-stuttgart | curated | 2 | 1 | 1 | 1 | 0 | 0 | 5111 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:hannover-unity-meetup | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8133 | ok |
| meetup:wpmeetup-potsdam | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7938 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7740 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8020 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8075 | ok |
| meetup:cybersecurity-stuttgart | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8075 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7991 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8381 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7732 | ok |
| meetup:pydata-berlin | curated | 1 | 1 | 1 | 1 | 1 | 0 | 235 | ok |
| meetup:munich-datageeks | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3317 | ok |
| meetup:ai-agenten-frankfurt | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8030 | ok |
| meetup:ai-agents-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7897 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7992 | ok |
| meetup:ai-school-leipzig | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7941 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7508 | ok |
| meetup:main-valley | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8014 | ok |
| meetup:padagility | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7896 | ok |
| meetup:node-code-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7965 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7987 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7960 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7990 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7964 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7663 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8072 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7962 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8030 | ok |
| meetup:ddd-muc | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7909 | ok |
| meetup:php-usergroup-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8012 | ok |
| meetup:aachen-maker-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7877 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8034 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8050 | ok |
| meetup:rethinking-ai-at-work | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7674 | ok |
| meetup:cologne-js | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7772 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8095 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8093 | ok |
| meetup:ki-klub-werder-havel | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8037 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7897 | ok |
| meetup:aws-user-group-mannheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8025 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8104 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7905 | ok |
| meetup:dortmund-ai-beavers | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8075 | ok |
| meetup:bitcoin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8131 | ok |
| meetup:angular-ruhr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8056 | ok |
| meetup:green-software-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:elixir-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:microservices-meetup-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7992 | ok |
| meetup:agile-wednesday-hannover | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7860 | ok |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:kotlin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8013 | ok |
| meetup:gamedev-xr-meetup-thuringen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8005 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7947 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8028 | ok |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8102 | ok |
| meetup:agile-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7995 | ok |
| meetup:data-science-regensburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7994 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8045 | ok |
| meetup:owasp_muenchen_stammtisch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7994 | ok |
| meetup:aws-usergroup-hannover | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7774 | ok |
| meetup:cocoaheads_ac | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7798 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8370 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7988 | ok |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8086 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8208 | ok |
| meetup:flutter-dach | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8072 | ok |
| meetup:cocoaheads-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7520 | ok |
| meetup:web-and-wine | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8057 | ok |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8055 | ok |
| meetup:cologne-rb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8029 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8060 | ok |
| meetup:mucplusplus | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8038 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:owasp-hamburg-stammtisch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:munich-rubyshift-ruby-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:ulm-k8s | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1067 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2126 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5232 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6164 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7066 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7882 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7964 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7759 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7451 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7848 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8078 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7856 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7745 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7990 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7830 | empty |
| meetup:awsughh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8035 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7759 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 712 | FAILED: not an iCalendar document |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 615 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1325 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2093 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2860 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3682 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4928 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5914 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5970 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6847 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7019 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7859 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7820 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7896 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7872 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7824 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8080 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7723 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8073 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7899 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8072 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8031 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:scrum-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7721 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7961 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7970 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8088 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8080 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:frontend-meetup-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8049 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7708 | empty |
| meetup:owasp-cologne-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7869 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8054 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7905 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:tech-talk-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7788 | empty |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:azure-serverless-koln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7861 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8068 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7970 | empty |
| meetup:tubingen-postgresql-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7902 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8114 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8051 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8254 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7939 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7891 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7875 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7613 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8085 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7930 | empty |
| meetup:phpug-rhein-neckar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7878 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7879 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7911 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7573 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7915 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7582 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8057 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7896 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7824 | empty |
| meetup:aws-usergroup-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:graphdb-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7810 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8319 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7841 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8152 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7868 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7844 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8062 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8035 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7864 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7924 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8083 | empty |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7942 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8071 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7891 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:claude-code-anonymous-bielefeld | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7905 | empty |
| meetup:munchen-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| meetup:berlin-microsoft-azure-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8032 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7968 | empty |
| meetup:ai-beavers-kiel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7931 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7905 | empty |
| meetup:codecentric-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7823 | empty |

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
| scrape:mpg | skipped |  |  | js: true (Playwright arrives later) |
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
| scrape:fraunhofer | deferred |  |  | cap of 4 pages per run |
| scrape:gi | deferred |  |  | cap of 4 pages per run |
| scrape:gi-fb-ki | deferred |  |  | cap of 4 pages per run |
| scrape:ai-hub-lmu | deferred |  |  | cap of 4 pages per run |
| scrape:tu-berlin | skipped |  |  | robots.txt disallows this path |
| scrape:hpi | skipped |  |  | robots.txt disallows this path |
| scrape:kit | ready | 32000 | 85 |  |
| scrape:helmholtz-ai | skipped |  |  | robots.txt disallows this path |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Other Germany | 67 | 63 | 4 |
| Berlin | 61 | 57 | 4 |
| Hamburg | 43 | 30 | 13 |
| Munich | 40 | 39 | 1 |
| Unknown | 37 | 35 | 2 |
| Cologne | 18 | 18 | 0 |
| Frankfurt | 15 | 14 | 1 |
| Stuttgart | 6 | 4 | 2 |
| Online (DE) | 1 | 1 | 0 |

Places inside "Other Germany" (after dedupe): Leipzig 10, Nuremberg 8, Hanover 8, Warendorf 6, Dortmund 4, Münster 4, Regensburg 3, Paderborn 3, Mannheim 3, Bremen 3, Kassel 2, Heidelberg 2, Augsburg 2, Dresden 2, Essen 2

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1249 |
| keyword | 496 |
| window | 452 |
| long | 5 |
| excluded | 2 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | Claude Meetup Januar | meetup:claude-meetup-frankfurt, hackevents-ai, brainberg, aieventlist-frankfurt, aieventlist-europe |
| 4 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 4 | build fridays - work on your startup alongside other founders (bring laptop) | meetup:ai-beavers, luma-hamburg, brainberg, hackevents-ai |
| 4 | #12 - Quo Vadis AI School Leipzig? | meetup:ai-school-leipzig, hackevents-ai, brainberg, aieventlist-europe |
| 3 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, aieventlist-berlin |
| 3 | AI Series: Anthropic - Pavel Izmailov | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 3 | Betreute Intelligenz in Erlangen bei Spirit Link (Newsflash + Barcamp) | meetup:betreute-intelligenz, brainberg, hackevents-ai |
| 3 | Vibe Coding Cologne / Let's learn AI assisted coding | meetup:pirateskills, hackevents-ai, brainberg |
| 3 | AI Agenten Frankfurt - Christmas Market Walk | meetup:ai-agenten-frankfurt, hackevents-ai, brainberg |

## Failed or empty sources

- hessian-ai: FAILED (not an iCalendar document)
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
- meetup:fra_aws: empty (0 items)
- meetup:ai-transformation-camp: empty (0 items)
- startupcity-hamburg: empty (0 items, 18 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch
- WARNING meetup:fra_aws: returned zero items after 7 days of items
- WARNING meetup:tech-talk-stuttgart: returned zero items after 7 days of items
- WARNING meetup:django-cologne: returned zero items after 7 days of items
- WARNING meetup:aws-user-group-bergstrasse: returned zero items after 7 days of items
- WARNING meetup:azure-serverless-koln: returned zero items after 7 days of items
- WARNING meetup:docker-black-forest: returned zero items after 7 days of items
- WARNING meetup:graphdb-dach: returned zero items after 7 days of items
- WARNING meetup:grafana-friends-nuremberg: returned zero items after 7 days of items
- WARNING meetup:aws-munich: returned zero items after 7 days of items
- WARNING meetup:munich-typo3-user-group: returned zero items after 7 days of items
- WARNING meetup:women-in-big-data-nrw: returned zero items after 7 days of items
- WARNING meetup:ftug-frankfurt-typo3-user-group: returned zero items after 7 days of items
- WARNING meetup:nextreality: returned zero items after 7 days of items
- WARNING meetup:frankfurter-it-freelancer-runde: returned zero items after 7 days of items
- WARNING meetup:rust-modern-systems-programming-in-leipzig: returned zero items after 7 days of items
- WARNING meetup:agtech-dresden: returned zero items after 7 days of items
- WARNING meetup:hannover-gophers: returned zero items after 7 days of items
- WARNING meetup:hamburg-wordpress-meetup: returned zero items after 7 days of items
- WARNING meetup:berlin-microsoft-azure-meetup: returned zero items after 7 days of items

## Meetup group discovery

- jugstuttgart: ICS ok
- azure-stuttgart: ICS ok
- owasp-hamburg-stammtisch: ICS ok
- munich-rubyshift-ruby-user-group: ICS ok
- ulm-k8s: ICS ok
- agentic-software-engineering-meetup-paderborn: ICS ok
- agentic-ai-in-mannheim: ICS ok
- aws-cologne: ICS ok
- ms-ignite-localhost: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 318 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
