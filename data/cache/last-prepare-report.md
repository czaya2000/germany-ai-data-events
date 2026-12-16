# Prepare run report

- Date: 2026-12-16 (window 120 days), mode: daily
- Feed sources: 333/335 reachable (99%), 6 disabled
- Totals: fetched 2564, in-window German 888, after keyword filter 385, after dedupe 277, known 276, new 1, sent to Claude 1, deferred by cap 0
- Ledger: 1061 entries, 0 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 25 | 25 | 25 | 25 | 0 | 294 | ok |
| brainberg | noisy | 245 | 158 | 43 | 43 | 14 | 0 | 3158 | ok |
| hackevents-ai | noisy | 181 | 141 | 111 | 110 | 69 | 0 | 554 | ok |
| aieventlist-europe | curated | 171 | 20 | 20 | 20 | 8 | 0 | 1242 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1096 | ok |
| devevents | noisy | 49 | 6 | 2 | 2 | 0 | 0 | 587 | ok |
| hackevents-data | noisy | 40 | 30 | 21 | 21 | 10 | 0 | 637 | ok |
| luma-berlin | noisy | 35 | 35 | 5 | 5 | 5 | 0 | 292 | ok |
| lmu | noisy | 20 | 10 | 1 | 1 | 1 | 0 | 1540 | ok |
| bwcon | noisy | 18 | 8 | 5 | 5 | 5 | 0 | 954 | ok |
| aieventlist-berlin | curated | 16 | 8 | 8 | 8 | 3 | 0 | 1226 | ok |
| luma-munich | noisy | 13 | 13 | 2 | 2 | 2 | 0 | 761 | ok |
| gfw-warendorf | curated | 11 | 11 | 5 | 5 | 5 | 0 | 1674 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4722 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8138 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 852 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 3793 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8572 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 3 | 1 | 1 | 1 | 0 | 8143 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8280 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8378 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8038 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8107 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8407 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8183 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8340 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7949 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8165 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8005 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8113 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8108 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8047 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8231 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8142 | ok |
| meetup:rust-berlin | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8130 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8019 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8025 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8116 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8097 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8116 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8105 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8092 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 7940 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8112 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8099 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8193 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8160 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8190 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8237 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8405 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8113 | ok |
| aieventlist-munich | curated | 8 | 5 | 5 | 5 | 2 | 0 | 1589 | ok |
| meetup:startup-factory-boost-network | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:betreute-intelligenz | curated | 7 | 3 | 3 | 3 | 3 | 0 | 8114 | ok |
| luma-hamburg | noisy | 7 | 7 | 1 | 1 | 0 | 0 | 1235 | ok |
| luma-frankfurt | noisy | 7 | 7 | 1 | 1 | 1 | 0 | 2003 | ok |
| meetup:aibuildersclub | noisy | 7 | 7 | 7 | 7 | 7 | 0 | 8239 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8160 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 7958 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 2 | 2 | 2 | 2 | 0 | 8246 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 2 | 0 | 2436 | ok |
| meetup:muenster-macht-agil | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 7942 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 7662 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 5 | 5 | 2 | 2 | 2 | 0 | 8425 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8271 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8100 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:cybersecurity-stuttgart | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8008 | ok |
| meetup:it-security-kassel | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8146 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8086 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7940 | ok |
| mcml | curated | 2 | 1 | 1 | 1 | 1 | 0 | 741 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 0 | 0 | 3145 | ok |
| aieventlist-cologne | curated | 2 | 2 | 2 | 2 | 2 | 0 | 3973 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:hannover-unity-meetup | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7924 | ok |
| meetup:wpmeetup-potsdam | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7951 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7717 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8101 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8120 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7884 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8057 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8060 | ok |
| meetup:pydata-berlin | curated | 1 | 1 | 1 | 1 | 1 | 0 | 287 | ok |
| meetup:munich-datageeks | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3266 | ok |
| meetup:ai-agenten-frankfurt | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8010 | ok |
| meetup:ai-agents-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7702 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| meetup:ai-school-leipzig | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8123 | ok |
| aieventlist-stuttgart | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4953 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7994 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7501 | ok |
| meetup:main-valley | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8103 | ok |
| meetup:padagility | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7926 | ok |
| meetup:node-code-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8263 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7893 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8067 | ok |
| meetup:owasp-cologne-chapter | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7950 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7994 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8182 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7985 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7764 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8017 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8026 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8069 | ok |
| meetup:ddd-muc | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8046 | ok |
| meetup:php-usergroup-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8054 | ok |
| meetup:aachen-maker-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8065 | ok |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7837 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8051 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8095 | ok |
| meetup:rethinking-ai-at-work | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7593 | ok |
| meetup:cologne-js | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7817 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8065 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7958 | ok |
| meetup:ki-klub-werder-havel | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8069 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7755 | ok |
| meetup:aws-user-group-mannheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7959 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8029 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8039 | ok |
| meetup:dortmund-ai-beavers | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8017 | ok |
| meetup:bitcoin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8080 | ok |
| meetup:angular-ruhr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7984 | ok |
| meetup:green-software-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:elixir-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8021 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8021 | ok |
| meetup:microservices-meetup-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8027 | ok |
| meetup:agile-wednesday-hannover | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8063 | ok |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7982 | ok |
| meetup:kotlin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7981 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8013 | ok |
| meetup:gamedev-xr-meetup-thuringen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7974 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7989 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8013 | ok |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7968 | ok |
| meetup:agile-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7985 | ok |
| meetup:data-science-regensburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8014 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8066 | ok |
| meetup:owasp_muenchen_stammtisch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:aws-usergroup-hannover | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7773 | ok |
| meetup:cocoaheads_ac | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7943 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7996 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8028 | ok |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7990 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8019 | ok |
| meetup:flutter-dach | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7945 | ok |
| meetup:cocoaheads-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8100 | ok |
| meetup:web-and-wine | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7974 | ok |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8000 | ok |
| meetup:cologne-rb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8088 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7901 | ok |
| meetup:mucplusplus | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7965 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7821 | ok |
| meetup:owasp-hamburg-stammtisch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8014 | ok |
| meetup:munich-rubyshift-ruby-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7801 | ok |
| meetup:ulm-k8s | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7958 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7990 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8008 | ok |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1161 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2168 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5161 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6180 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7189 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7908 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7894 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7414 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8037 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7861 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7807 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8032 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8070 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7799 | empty |
| meetup:awsughh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7742 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 989 | FAILED: not an iCalendar document |
| deutschlandki | curated | 0 | 0 | 0 | 0 | 0 | 1 | 4003 | FAILED: fetch failed |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 874 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 503 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1141 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1961 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2772 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4567 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5348 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6047 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6556 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6993 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7591 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7870 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7948 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8153 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8047 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8094 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8031 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7928 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7876 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7859 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7708 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8048 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8153 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8104 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7863 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7918 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8136 | empty |
| meetup:scrum-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7835 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7676 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:frontend-meetup-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7894 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7990 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8248 | empty |
| meetup:tech-talk-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7794 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:azure-serverless-koln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7783 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7951 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7951 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7862 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8126 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7895 | empty |
| meetup:tubingen-postgresql-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7594 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7810 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7855 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8032 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8063 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7900 | empty |
| meetup:phpug-rhein-neckar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7916 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7893 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7816 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8106 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7933 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7873 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7706 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7943 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7804 | empty |
| meetup:aws-usergroup-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:graphdb-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7770 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7939 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7917 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7779 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7899 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7952 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8035 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8252 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8066 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8066 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7764 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:claude-code-anonymous-bielefeld | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:munchen-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8060 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7857 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8052 | empty |
| meetup:berlin-microsoft-azure-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| meetup:ai-beavers-kiel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7929 | empty |
| meetup:codecentric-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |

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
| Other Germany | 64 | 64 | 0 |
| Berlin | 61 | 61 | 0 |
| Hamburg | 42 | 42 | 0 |
| Munich | 38 | 37 | 1 |
| Unknown | 36 | 36 | 0 |
| Cologne | 16 | 16 | 0 |
| Frankfurt | 14 | 14 | 0 |
| Stuttgart | 5 | 5 | 0 |
| Online (DE) | 1 | 1 | 0 |

Places inside "Other Germany" (after dedupe): Leipzig 10, Nuremberg 7, Hanover 7, Warendorf 6, Dortmund 4, Münster 4, Regensburg 3, Paderborn 3, Mannheim 3, Bremen 3, Kassel 2, Heidelberg 2, Augsburg 2, Dresden 2, Essen 2

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1253 |
| keyword | 501 |
| window | 417 |
| long | 5 |
| excluded | 2 |
| cancelled | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Claude Meetup Januar | meetup:claude-meetup-frankfurt, hackevents-ai, brainberg, aieventlist-frankfurt, aieventlist-europe |
| 5 | DATA festival Munich 2027 / Data & AI Event | agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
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
- deutschlandki: FAILED (fetch failed)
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
- startupcity-hamburg: empty (0 items, 16 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch

## Notes

- Ledger/ health/ cache files written; elapsed 315 s.
