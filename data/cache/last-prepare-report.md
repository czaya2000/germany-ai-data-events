# Prepare run report

- Date: 2026-12-06 (window 120 days), mode: daily
- Feed sources: 298/298 reachable (100%), 6 disabled
- Totals: fetched 2584, in-window German 913, after keyword filter 426, after dedupe 281, known 278, new 3, sent to Claude 3, deferred by cap 0
- Ledger: 1122 entries, 11 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1016 | 22 | 22 | 22 | 21 | 0 | 512 | ok |
| brainberg | noisy | 269 | 186 | 52 | 51 | 6 | 0 | 2553 | ok |
| hackevents-ai | noisy | 169 | 136 | 112 | 111 | 64 | 0 | 333 | ok |
| aieventlist-europe | curated | 154 | 17 | 17 | 17 | 6 | 0 | 846 | ok |
| confstech | noisy | 138 | 2 | 0 | 0 | 0 | 0 | 1039 | ok |
| deutschlandki | curated | 51 | 13 | 13 | 13 | 13 | 0 | 546 | ok |
| hackevents-data | noisy | 47 | 37 | 30 | 30 | 11 | 0 | 754 | ok |
| luma-berlin | noisy | 35 | 35 | 3 | 3 | 3 | 0 | 290 | ok |
| devevents | noisy | 30 | 2 | 1 | 1 | 1 | 0 | 287 | ok |
| lmu | noisy | 20 | 14 | 0 | 0 | 0 | 0 | 782 | ok |
| aieventlist-berlin | curated | 16 | 6 | 6 | 6 | 2 | 0 | 811 | ok |
| bwcon | noisy | 16 | 7 | 5 | 5 | 5 | 0 | 686 | ok |
| luma-munich | noisy | 14 | 14 | 5 | 5 | 5 | 0 | 836 | ok |
| luma-hamburg | noisy | 11 | 11 | 2 | 2 | 2 | 0 | 1221 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 9 | 9 | 9 | 0 | 4747 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8082 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 859 | ok |
| aieventlist-munich | curated | 10 | 7 | 7 | 7 | 3 | 0 | 1651 | ok |
| gfw-warendorf | curated | 10 | 10 | 6 | 6 | 6 | 0 | 1542 | ok |
| meetup:jug-bb | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 4379 | ok |
| meetup:silicon-allee-events | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8547 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8210 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8233 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8223 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8175 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8156 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8454 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8248 | ok |
| meetup:java-user-group-hannover | noisy | 10 | 3 | 3 | 3 | 3 | 0 | 7799 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8302 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8148 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8150 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8095 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8155 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8397 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8230 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8088 | ok |
| meetup:rust-berlin | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8062 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7995 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8396 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8098 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 7984 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7812 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8105 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8147 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 10 | 10 | 4 | 4 | 0 | 8091 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7961 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8000 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8094 | ok |
| meetup:startup-factory-boost-network | noisy | 9 | 8 | 0 | 0 | 0 | 0 | 8232 | ok |
| meetup:aibuildersclub | noisy | 9 | 9 | 9 | 9 | 9 | 0 | 8256 | ok |
| meetup:betreute-intelligenz | curated | 8 | 4 | 4 | 4 | 4 | 0 | 8000 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 7 | 7 | 1 | 1 | 1 | 0 | 8202 | ok |
| meetup:bliss-speaker-series | curated | 6 | 6 | 6 | 6 | 6 | 0 | 8110 | ok |
| meetup:pirateskills | curated | 6 | 3 | 3 | 3 | 3 | 0 | 8170 | ok |
| meetup:muenster-macht-agil | noisy | 6 | 6 | 0 | 0 | 0 | 0 | 8075 | ok |
| luma-frankfurt | noisy | 5 | 5 | 1 | 1 | 1 | 0 | 2287 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 5 | 4 | 1 | 1 | 1 | 0 | 8103 | ok |
| aieventlist-frankfurt | curated | 4 | 1 | 1 | 1 | 1 | 0 | 2628 | ok |
| meetup:pydata-berlin | curated | 3 | 3 | 3 | 3 | 3 | 0 | 363 | ok |
| aieventlist-stuttgart | curated | 3 | 3 | 3 | 3 | 2 | 0 | 5131 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 1 | 0 | 0 | 0 | 0 | 8085 | ok |
| meetup:code-for-munster | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 7892 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 7944 | ok |
| meetup:it-security-kassel | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8089 | ok |
| meetup:wpmeetup-frankfurt | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:ai-agenten-frankfurt | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8020 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8088 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8043 | ok |
| mcml | curated | 2 | 2 | 2 | 2 | 2 | 0 | 861 | ok |
| hessian-ai | curated | 2 | 2 | 1 | 1 | 1 | 0 | 736 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 0 | 0 | 3397 | ok |
| meetup:hannover-unity-meetup | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8004 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7856 | ok |
| meetup:node-code-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7963 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7783 | ok |
| meetup:spawnpoint | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7871 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8000 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8021 | ok |
| meetup:cologne-js | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7932 | ok |
| meetup:ki-klub-werder-havel | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7979 | ok |
| meetup:graphdb-dach | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 7910 | ok |
| meetup:nurnberg-aws-user-group | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8080 | ok |
| meetup:bitcoin-munich | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8038 | ok |
| meetup:munich-typo3-user-group | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8007 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8025 | ok |
| meetup:berlin-ai-tech-talk | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8020 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8001 | ok |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8029 | ok |
| meetup:pydata-hamburg | curated | 1 | 1 | 1 | 1 | 0 | 0 | 1077 | ok |
| meetup:ai-professionals-munich | curated | 1 | 1 | 1 | 1 | 0 | 0 | 2098 | ok |
| meetup:maikers-ai-community | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8071 | ok |
| meetup:ai-agents-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7886 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:ai-school-leipzig | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7979 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8039 | ok |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7878 | ok |
| meetup:ai-transformation-camp | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| aieventlist-cologne | curated | 1 | 1 | 1 | 1 | 1 | 0 | 4276 | ok |
| meetup:pydata-munchen | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1017 | ok |
| meetup:tech-talk-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3528 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7550 | ok |
| meetup:net-user-group-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:main-valley | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8037 | ok |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8036 | ok |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7996 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:hamburger-indie-treff | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8000 | ok |
| meetup:padagility | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8030 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8130 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7901 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8009 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8039 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8166 | ok |
| meetup:azure-serverless-koln | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8045 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:webmontag-kassel | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:hannovr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7993 | ok |
| meetup:cybersecurity-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8001 | ok |
| meetup:aws-user-group-bodensee | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8014 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7956 | ok |
| meetup:auditing-ai-beyond-the-prompt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8017 | ok |
| meetup:aws-usergroup-munsterland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:digitalhubms | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7970 | ok |
| meetup:phpug-rhein-neckar | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:docker-black-forest | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7890 | ok |
| meetup:ddd-muc | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7995 | ok |
| meetup:php-usergroup-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7960 | ok |
| meetup:aachen-maker-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8073 | ok |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7519 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8023 | ok |
| meetup:rethinking-ai-at-work | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7617 | ok |
| meetup:scrumtisch-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:domain-driven-design-rhein-main | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:webwirtschaft | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7767 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8021 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8060 | ok |
| meetup:gamecreatorscologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7996 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7922 | ok |
| meetup:big-data-and-ai-saxony | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7894 | ok |
| meetup:aws-user-group-mannheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:aws-usergroup-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8026 | ok |
| meetup:dusseldorf-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7995 | ok |
| meetup:tech-kalinen-muensterland | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:identibeer-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7994 | ok |
| meetup:grafana-friends-nuremberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7980 | ok |
| meetup:dortmund-ai-beavers | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7977 | ok |
| meetup:aws-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:angular-ruhr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8016 | ok |
| meetup:green-software-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7988 | ok |
| meetup:microsoft-data-ai-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8238 | ok |
| meetup:elixir-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:applydata-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7939 | ok |
| meetup:women-in-big-data-nrw | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7994 | ok |
| meetup:java-user-group-munchen-jugm | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8000 | ok |
| meetup:codeforcologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8087 | ok |
| meetup:rust-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8069 | ok |
| meetup:berlin-ethereum-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8004 | ok |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:producttank-heidelberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8057 | ok |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7977 | ok |
| meetup:nextreality | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7978 | ok |
| meetup:frankfurter-it-freelancer-runde | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7975 | ok |
| meetup:microservices-meetup-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7918 | ok |
| meetup:agile-wednesday-hannover | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8007 | ok |
| meetup:kotlin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7944 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7995 | ok |
| meetup:gamedev-xr-meetup-thuringen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7964 | ok |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8000 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:claude-code-anonymous-bielefeld | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8036 | ok |
| meetup:it-freelancer-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7923 | ok |
| meetup:munchen-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8001 | ok |
| meetup:elixir-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:agtech-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7983 | ok |
| meetup:hannover-gophers | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7960 | ok |
| meetup:hamburg-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7983 | ok |
| meetup:agile-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3078 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5076 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6099 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7225 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7712 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7347 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7928 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7877 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7919 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:awsughh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 730 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1992 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2865 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5042 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5861 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6002 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6860 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7003 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7849 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7917 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:azure-bonn-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7918 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7974 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7762 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7780 | empty |
| meetup:wpmeetup-potsdam | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7704 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8031 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8116 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:scrum-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7748 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7881 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7845 | empty |
| meetup:owasp-cologne-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7922 | empty |
| meetup:rewe-digital-events-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8069 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:tech-talk-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7788 | empty |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7743 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7890 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7974 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7892 | empty |
| meetup:tubingen-postgresql-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7823 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8035 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7892 | empty |
| meetup:tech-n-talk-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7915 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7930 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:purple-elbe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7911 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7961 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7812 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7860 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7846 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7788 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| scrape:allai | not due |  |  | weekend |
| scrape:frankeundschwarz | not due |  |  | weekend |
| scrape:eventseye | not due |  |  | weekend |
| scrape:conferenceindex | not due |  |  | weekend |
| scrape:ki-verband-community | skipped |  |  | js: true (Playwright arrives later) |
| scrape:ki-verband-events | not due |  |  | weekend |
| scrape:bitkom | not due |  |  | weekend |
| scrape:bifold | not due |  |  | weekend |
| scrape:cyber-valley | skipped |  |  | js: true (Playwright arrives later) |
| scrape:lamarr | not due |  |  | weekend |
| scrape:scads | skipped |  |  | js: true (Playwright arrives later) |
| scrape:appliedai | not due |  |  | weekend |
| scrape:ellis | not due |  |  | weekend |
| scrape:ellis-tuebingen | not due |  |  | weekend |
| scrape:tum-mdsi | not due |  |  | weekend |
| scrape:tu-berlin | not due |  |  | weekend |
| scrape:hpi | not due |  |  | weekend |
| scrape:kit | not due |  |  | weekend |
| scrape:helmholtz-ai | not due |  |  | weekend |
| scrape:fraunhofer | not due |  |  | weekend |
| scrape:gi | not due |  |  | weekend |
| scrape:gi-fb-ki | not due |  |  | weekend |
| scrape:mpg | skipped |  |  | js: true (Playwright arrives later) |
| scrape:ai-hub-lmu | not due |  |  | weekend |
| scrape:unternehmertum | not due |  |  | weekend |
| scrape:nextmedia-hamburg | not due |  |  | weekend |
| scrape:techquartier | skipped |  |  | js: true (Playwright arrives later) |
| scrape:starthub-hessen | not due |  |  | weekend |
| scrape:startplatz | not due |  |  | weekend |
| scrape:startup-region-stuttgart | not due |  |  | weekend |
| scrape:it-region-stuttgart | not due |  |  | weekend |
| scrape:aitinkerers-berlin | not due |  |  | weekend |
| scrape:aitinkerers-munich | not due |  |  | weekend |
| scrape:aitinkerers-hamburg | not due |  |  | weekend |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Berlin | 73 | 73 | 0 |
| Other Germany | 62 | 61 | 1 |
| Munich | 39 | 39 | 0 |
| Hamburg | 35 | 35 | 0 |
| Unknown | 31 | 31 | 0 |
| Frankfurt | 16 | 15 | 1 |
| Cologne | 13 | 12 | 1 |
| Stuttgart | 8 | 8 | 0 |
| Online (DE) | 4 | 4 | 0 |

Places inside "Other Germany" (after dedupe): Leipzig 12, Nuremberg 10, Warendorf 7, Hanover 5, Dortmund 4, Dresden 4, Kassel 2, Karlsruhe 2, Freiburg 2, Münster 2, Mannheim 2, Fürth 1, Regensburg 1, Erfurt 1, Halle 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1228 |
| keyword | 487 |
| window | 439 |
| long | 4 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | #0XX Bastelrunde - Event Driven Development | meetup:lorawan-leipzig-usergroup, brainberg |
| 4 | AI hackathon @ reply | meetup:maikers-ai-community, meetup:graphdb-dach, hackevents-ai, brainberg |
| 4 | Data, Demos & Festive Cheer: Christmas Meetup | meetup:pass-microsoft-data-platform-usergroup-rheinland, hackevents-ai, hackevents-data, brainberg |
| 4 | AWS User Group Berlin Session - December 2026 | meetup:berlinawsug, hackevents-ai, hackevents-data, brainberg |
| 4 | Gute Vorsätze und erfolgreiche Pläne - alles was ihr für 2027 braucht | meetup:microsoft-data-ai-berlin, hackevents-ai, hackevents-data, brainberg |
| 4 | PyData Global 2026 | meetup:pydata-berlin, meetup:pydata-hamburg, meetup:ai-professionals-munich, meetup:pydata-munchen |
| 4 | #12 - Quo Vadis AI School Leipzig? | meetup:ai-school-leipzig, hackevents-ai, brainberg, aieventlist-europe |
| 4 | Hackers Want In. The EU Wants Secure Products | devevents, hackevents-ai, hackevents-data, brainberg |
| 3 | BLISS x Volkswagen: AI in Business – Redesigning Work & Human-AI Collaboration | meetup:bliss-speaker-series, hackevents-ai, hackevents-data |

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
- meetup:berlinai: empty (0 items)
- meetup:agentic-ai-frankfurt: empty (0 items)
- meetup:sovereign-ai-meetup-ulm: empty (0 items)
- meetup:ai-cloud-innovation-karlsruhe: empty (0 items)
- meetup:artificial-intelligence-meetup-frankfurt: empty (0 items)
- meetup:heidelberg-knowledge-graph-ai-hub: empty (0 items)
- meetup:munich-snowflake-data-cloud-meetup-group: empty (0 items)
- meetup:beads-berlin-ecosystem-for-analytics-and-data-systems: empty (0 items)
- meetup:awsughh: empty (0 items)
- meetup:fra_aws: empty (0 items)
- startupcity-hamburg: empty (0 items, 26 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch
- WARNING meetup:give-a-go: returned zero items after 7 days of items

## Notes

- Ledger/ health/ cache files written; elapsed 272 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
