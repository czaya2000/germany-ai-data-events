# Prepare run report

- Date: 2026-12-04 (window 120 days), mode: daily
- Feed sources: 287/287 reachable (100%), 6 disabled
- Totals: fetched 2147, in-window German 904, after keyword filter 422, after dedupe 274, known 267, new 7, sent to Claude 7, deferred by cap 0
- Ledger: 1079 entries, 97 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 577 | 14 | 14 | 14 | 11 | 0 | 388 | ok |
| brainberg | noisy | 261 | 179 | 54 | 52 | 7 | 0 | 3567 | ok |
| hackevents-ai | noisy | 175 | 141 | 117 | 116 | 67 | 0 | 922 | ok |
| aieventlist-europe | curated | 153 | 18 | 18 | 18 | 6 | 0 | 1253 | ok |
| confstech | noisy | 138 | 2 | 0 | 0 | 0 | 0 | 1112 | ok |
| deutschlandki | curated | 51 | 12 | 12 | 12 | 12 | 0 | 768 | ok |
| hackevents-data | noisy | 46 | 35 | 30 | 30 | 11 | 0 | 309 | ok |
| luma-berlin | noisy | 41 | 41 | 4 | 4 | 4 | 0 | 348 | ok |
| devevents | noisy | 28 | 1 | 1 | 1 | 1 | 0 | 542 | ok |
| lmu | noisy | 20 | 11 | 1 | 1 | 1 | 0 | 1269 | ok |
| luma-munich | noisy | 19 | 19 | 2 | 2 | 2 | 0 | 759 | ok |
| luma-hamburg | noisy | 17 | 17 | 3 | 3 | 3 | 0 | 1325 | ok |
| bwcon | noisy | 17 | 8 | 5 | 5 | 5 | 0 | 911 | ok |
| aieventlist-berlin | curated | 16 | 6 | 6 | 6 | 2 | 0 | 1404 | ok |
| aieventlist-munich | curated | 11 | 8 | 8 | 8 | 5 | 0 | 1573 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 9 | 9 | 9 | 0 | 4833 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8095 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 788 | ok |
| gfw-warendorf | curated | 10 | 10 | 6 | 6 | 6 | 0 | 1645 | ok |
| meetup:jug-bb | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 4129 | ok |
| meetup:silicon-allee-events | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8542 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8220 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8147 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8297 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8327 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8101 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8357 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8232 | ok |
| meetup:java-user-group-hannover | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7762 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8331 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8129 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8157 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8152 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8093 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8068 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8242 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8197 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8071 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8110 | ok |
| meetup:rust-berlin | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8158 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7979 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8099 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8135 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7954 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8076 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8139 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8171 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 10 | 10 | 4 | 4 | 0 | 8064 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7954 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 7922 | ok |
| meetup:startup-factory-boost-network | noisy | 9 | 7 | 0 | 0 | 0 | 0 | 8272 | ok |
| meetup:aibuildersclub | noisy | 9 | 9 | 9 | 9 | 9 | 0 | 8144 | ok |
| meetup:betreute-intelligenz | curated | 8 | 4 | 4 | 4 | 4 | 0 | 8173 | ok |
| meetup:bliss-speaker-series | curated | 6 | 6 | 6 | 6 | 6 | 0 | 8171 | ok |
| meetup:pirateskills | curated | 6 | 3 | 3 | 3 | 3 | 0 | 8173 | ok |
| meetup:muenster-macht-agil | noisy | 6 | 6 | 0 | 0 | 0 | 0 | 8065 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 6 | 6 | 1 | 1 | 1 | 0 | 8231 | ok |
| luma-frankfurt | noisy | 5 | 5 | 2 | 2 | 2 | 0 | 1998 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 5 | 4 | 1 | 1 | 1 | 0 | 8085 | ok |
| mcml | curated | 4 | 3 | 2 | 2 | 2 | 0 | 1209 | ok |
| aieventlist-frankfurt | curated | 4 | 1 | 1 | 1 | 1 | 0 | 2572 | ok |
| meetup:hannover-unity-meetup | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8058 | ok |
| meetup:pydata-berlin | curated | 3 | 3 | 3 | 3 | 3 | 0 | 443 | ok |
| meetup:prompting-lab | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 8014 | ok |
| aieventlist-stuttgart | curated | 3 | 3 | 3 | 3 | 3 | 0 | 4915 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 1 | 0 | 0 | 0 | 0 | 8083 | ok |
| meetup:code-for-munster | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8035 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 7930 | ok |
| meetup:it-security-kassel | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 7981 | ok |
| meetup:wpmeetup-frankfurt | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8031 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8083 | ok |
| hessian-ai | curated | 2 | 2 | 1 | 1 | 1 | 0 | 1079 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 1 | 0 | 3491 | ok |
| meetup:jug-hamburg | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7562 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7734 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7760 | ok |
| meetup:spawnpoint | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7902 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8036 | ok |
| meetup:cologne-js | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7873 | ok |
| meetup:ki-klub-werder-havel | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8013 | ok |
| meetup:graphdb-dach | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 7847 | ok |
| meetup:nurnberg-aws-user-group | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8109 | ok |
| meetup:dortmund-ai-beavers | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8002 | ok |
| meetup:bitcoin-munich | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7967 | ok |
| meetup:munich-typo3-user-group | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8215 | ok |
| meetup:pydata-hamburg | curated | 1 | 1 | 1 | 1 | 0 | 0 | 1144 | ok |
| meetup:ai-professionals-munich | curated | 1 | 1 | 1 | 1 | 0 | 0 | 2146 | ok |
| meetup:maikers-ai-community | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8118 | ok |
| meetup:ai-agenten-frankfurt | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8003 | ok |
| meetup:berlinai | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7947 | ok |
| meetup:ai-agents-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7886 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8021 | ok |
| meetup:ai-school-leipzig | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8028 | ok |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7835 | ok |
| meetup:ai-transformation-camp | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| aieventlist-cologne | curated | 1 | 1 | 1 | 1 | 1 | 0 | 4292 | ok |
| meetup:pydata-munchen | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 526 | ok |
| meetup:net-user-group-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8027 | ok |
| meetup:main-valley | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8081 | ok |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7747 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8122 | ok |
| meetup:hamburger-indie-treff | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:give-a-go | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7737 | ok |
| meetup:padagility | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8005 | ok |
| meetup:node-code-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7934 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7986 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8068 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7990 | ok |
| meetup:azure-serverless-koln | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8189 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8032 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8030 | ok |
| meetup:react-berlin-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8000 | ok |
| meetup:webmontag-kassel | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7940 | ok |
| meetup:hannovr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7976 | ok |
| meetup:cybersecurity-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7964 | ok |
| meetup:aws-user-group-bodensee | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7962 | ok |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8005 | ok |
| meetup:auditing-ai-beyond-the-prompt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8021 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8072 | ok |
| meetup:aws-usergroup-munsterland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8005 | ok |
| meetup:digitalhubms | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7947 | ok |
| meetup:phpug-rhein-neckar | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8025 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:docker-black-forest | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:ddd-muc | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8034 | ok |
| meetup:php-usergroup-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7974 | ok |
| meetup:aachen-maker-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7993 | ok |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7706 | ok |
| meetup:ksug-in | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7944 | ok |
| meetup:rethinking-ai-at-work | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7687 | ok |
| meetup:scrumtisch-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8082 | ok |
| meetup:domain-driven-design-rhein-main | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7988 | ok |
| meetup:webwirtschaft | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7800 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8085 | ok |
| meetup:gamecreatorscologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8013 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7908 | ok |
| meetup:big-data-and-ai-saxony | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8069 | ok |
| meetup:aws-user-group-mannheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8019 | ok |
| meetup:aws-usergroup-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8068 | ok |
| meetup:dusseldorf-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7949 | ok |
| meetup:tech-kalinen-muensterland | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:identibeer-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:grafana-friends-nuremberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8245 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:aws-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7747 | ok |
| meetup:angular-ruhr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8045 | ok |
| meetup:green-software-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:microsoft-data-ai-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8171 | ok |
| meetup:elixir-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7990 | ok |
| meetup:exchange-user-group-owl | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:applydata-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7975 | ok |
| meetup:women-in-big-data-nrw | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8019 | ok |
| meetup:java-user-group-munchen-jugm | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:codeforcologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:rust-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8089 | ok |
| meetup:berlin-ethereum-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8248 | ok |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7933 | ok |
| meetup:producttank-heidelberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7976 | ok |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7953 | ok |
| meetup:nextreality | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:frankfurter-it-freelancer-runde | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7955 | ok |
| meetup:microservices-meetup-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8081 | ok |
| meetup:agile-wednesday-hannover | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7727 | ok |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:kotlin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8009 | ok |
| meetup:gamedev-xr-meetup-thuringen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7956 | ok |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7985 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3152 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5115 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6127 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7136 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7699 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7302 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7807 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7831 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:kassel-data-science-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8036 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:awsughh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 819 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1462 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2401 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3182 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4760 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5423 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6010 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6436 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7025 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7426 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7846 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8299 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:azure-bonn-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8046 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7873 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7674 | empty |
| meetup:wpmeetup-potsdam | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7858 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7792 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8043 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:meetup-group-tfyvuydp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7939 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:scrum-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7620 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7874 | empty |
| meetup:owasp-cologne-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:rewe-digital-events-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8075 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8046 | empty |
| meetup:tech-talk-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7762 | empty |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7933 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7873 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7788 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7809 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7924 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7894 | empty |
| meetup:tubingen-postgresql-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7814 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7961 | empty |
| meetup:tech-n-talk-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:bass-hb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7918 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7911 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:purple-elbe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7889 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7964 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7831 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7952 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7890 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7948 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7872 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7830 | empty |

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
| scrape:allai | ready | 21075 | 39 |  |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Berlin | 70 | 67 | 3 |
| Other Germany | 58 | 58 | 0 |
| Munich | 38 | 37 | 1 |
| Hamburg | 38 | 35 | 3 |
| Unknown | 30 | 30 | 0 |
| Frankfurt | 16 | 16 | 0 |
| Cologne | 12 | 12 | 0 |
| Stuttgart | 8 | 8 | 0 |
| Online (DE) | 4 | 4 | 0 |

Places inside "Other Germany" (after dedupe): Leipzig 13, Nuremberg 10, Warendorf 7, Dortmund 5, Hanover 5, Dresden 3, Karlsruhe 2, Freiburg 2, Münster 2, Heidelberg 2, Fürth 1, Erfurt 1, Kassel 1, Halle 1, Werder (Havel) 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 808 |
| keyword | 481 |
| window | 431 |
| long | 4 |
| excluded | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 7 | AI Coding Summit Berlin | meetup:berlinai, agentconfs, brainberg, hackevents-ai, aieventlist-berlin, aieventlist-europe |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | #0XX Bastelrunde - Event Driven Development | meetup:lorawan-leipzig-usergroup, brainberg |
| 5 | DevFest Munich 2026 - Munich Innovates: AI, Cloud & Beyond | hackevents-ai, hackevents-data, brainberg, aieventlist-munich, aieventlist-europe |
| 4 | AI hackathon @ reply | meetup:maikers-ai-community, meetup:graphdb-dach, hackevents-ai, brainberg |
| 4 | Data, Demos & Festive Cheer: Christmas Meetup | meetup:pass-microsoft-data-platform-usergroup-rheinland, hackevents-ai, hackevents-data, brainberg |
| 4 | AWS User Group Berlin Session - December 2026 | meetup:berlinawsug, hackevents-ai, hackevents-data, brainberg |
| 4 | Gute Vorsätze und erfolgreiche Pläne - alles was ihr für 2027 braucht | meetup:microsoft-data-ai-berlin, hackevents-ai, hackevents-data, brainberg |
| 4 | PyData Global 2026 | meetup:pydata-berlin, meetup:pydata-hamburg, meetup:ai-professionals-munich, meetup:pydata-munchen |
| 4 | #12 - Quo Vadis AI School Leipzig? | meetup:ai-school-leipzig, hackevents-ai, brainberg, aieventlist-europe |

## Failed or empty sources

- meetup:munich-datageeks: empty (0 items)
- meetup:ibmpoweraiberlin: empty (0 items)
- meetup:data-ai-meetup-koln: empty (0 items)
- meetup:data-visualization-meetup-hamburg: empty (0 items)
- meetup:berlin-computer-vision-group: empty (0 items)
- meetup:berlin-women-in-machine-learning-and-data-science: empty (0 items)
- meetup:kaggle-berlin: empty (0 items)
- meetup:data-science-and-ai-frankfurt: empty (0 items)
- meetup:applydata-munich: empty (0 items)
- meetup:hamburg-data-science-meetup: empty (0 items)
- meetup:clickhouse-meetup-munich: empty (0 items)
- meetup:agentic-ai-frankfurt: empty (0 items)
- meetup:sovereign-ai-meetup-ulm: empty (0 items)
- meetup:ai-cloud-innovation-karlsruhe: empty (0 items)
- meetup:kassel-data-science-meetup: empty (0 items)
- meetup:artificial-intelligence-meetup-frankfurt: empty (0 items)
- meetup:heidelberg-knowledge-graph-ai-hub: empty (0 items)
- meetup:munich-snowflake-data-cloud-meetup-group: empty (0 items)
- meetup:beads-berlin-ecosystem-for-analytics-and-data-systems: empty (0 items)
- meetup:awsughh: empty (0 items)
- meetup:fra_aws: empty (0 items)
- startupcity-hamburg: empty (0 items, 28 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch
- WARNING meetup:clickhouse-meetup-munich: returned zero items after 7 days of items
- WARNING meetup:heidelberg-knowledge-graph-ai-hub: returned zero items after 7 days of items
- WARNING meetup:beads-berlin-ecosystem-for-analytics-and-data-systems: returned zero items after 7 days of items
- WARNING meetup:awsughh: returned zero items after 7 days of items
- WARNING meetup:rewe-digital-events-cologne: returned zero items after 7 days of items
- WARNING meetup:tubingen-postgresql-meetup-group: returned zero items after 7 days of items
- WARNING meetup:42-shades-of-it: returned zero items after 7 days of items
- WARNING meetup:devops-freiburg: returned zero items after 7 days of items
- WARNING meetup:gdg-hannover: returned zero items after 7 days of items
- WARNING meetup:bonn-bitcoin-meetup: returned zero items after 7 days of items
- WARNING meetup:global-ai-munich: returned zero items after 7 days of items
- WARNING meetup:bass-hb: returned zero items after 7 days of items
- WARNING meetup:obi-tech-talks: returned zero items after 7 days of items
- WARNING meetup:azure-dev-munich: returned zero items after 7 days of items

## Meetup group discovery

- ai-for-non-techies: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 262 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-02-27
