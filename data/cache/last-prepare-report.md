# Prepare run report

- Date: 2026-11-29 (window 120 days), mode: daily
- Feed sources: 258/258 reachable (100%), 6 disabled
- Totals: fetched 2267, in-window German 1023, after keyword filter 509, after dedupe 320, known 307, new 13, sent to Claude 13, deferred by cap 0
- Ledger: 1190 entries, 11 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 608 | 12 | 12 | 12 | 8 | 0 | 225 | ok |
| brainberg | noisy | 302 | 221 | 78 | 75 | 15 | 0 | 3347 | ok |
| hackevents-ai | noisy | 204 | 174 | 143 | 140 | 87 | 0 | 337 | ok |
| aieventlist-europe | curated | 159 | 18 | 18 | 18 | 8 | 0 | 744 | ok |
| confstech | noisy | 138 | 2 | 0 | 0 | 0 | 0 | 1011 | ok |
| deutschlandki | curated | 55 | 15 | 15 | 15 | 15 | 0 | 316 | ok |
| hackevents-data | noisy | 50 | 40 | 32 | 32 | 8 | 0 | 770 | ok |
| luma-berlin | noisy | 42 | 42 | 6 | 6 | 6 | 0 | 642 | ok |
| bwcon | noisy | 22 | 13 | 5 | 5 | 5 | 0 | 647 | ok |
| lmu | noisy | 20 | 15 | 1 | 1 | 1 | 0 | 701 | ok |
| luma-munich | noisy | 18 | 18 | 3 | 3 | 3 | 0 | 528 | ok |
| devevents | noisy | 18 | 0 | 0 | 0 | 0 | 0 | 199 | ok |
| aieventlist-berlin | curated | 17 | 7 | 7 | 7 | 3 | 0 | 1030 | ok |
| luma-hamburg | noisy | 16 | 16 | 2 | 2 | 2 | 0 | 1278 | ok |
| aieventlist-munich | curated | 11 | 8 | 8 | 8 | 5 | 0 | 1973 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8180 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 484 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4590 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8425 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 8221 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8234 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8153 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8168 | ok |
| meetup:uxchange | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8102 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8190 | ok |
| meetup:java-user-group-hannover | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8107 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8154 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8086 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8157 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8087 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8191 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8115 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8216 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7923 | ok |
| meetup:rust-berlin | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8129 | ok |
| meetup:aibuildersclub | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8397 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7998 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8041 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8077 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8110 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8105 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8127 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 10 | 10 | 4 | 4 | 0 | 8091 | ok |
| meetup:it-agile-community-events | noisy | 10 | 9 | 1 | 1 | 1 | 0 | 7978 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 9 | 9 | 3 | 3 | 3 | 0 | 8215 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 8 | 8 | 7 | 7 | 7 | 0 | 4637 | ok |
| meetup:betreute-intelligenz | curated | 8 | 4 | 4 | 4 | 4 | 0 | 8540 | ok |
| luma-frankfurt | noisy | 8 | 8 | 2 | 2 | 1 | 0 | 1939 | ok |
| meetup:bliss-speaker-series | curated | 7 | 7 | 7 | 7 | 7 | 0 | 8192 | ok |
| meetup:pirateskills | curated | 7 | 4 | 4 | 4 | 4 | 0 | 8401 | ok |
| meetup:ibm-developers | noisy | 7 | 7 | 7 | 2 | 0 | 0 | 8085 | ok |
| meetup:muenster-macht-agil | noisy | 7 | 7 | 0 | 0 | 0 | 0 | 8085 | ok |
| aieventlist-frankfurt | curated | 5 | 2 | 2 | 2 | 1 | 0 | 2944 | ok |
| gfw-warendorf | curated | 5 | 5 | 3 | 3 | 3 | 0 | 1230 | ok |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 8021 | ok |
| mcml | curated | 4 | 4 | 3 | 3 | 3 | 0 | 486 | ok |
| hessian-ai | curated | 4 | 4 | 3 | 3 | 3 | 0 | 739 | ok |
| meetup:startup-factory-boost-network | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:hannover-unity-meetup | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8096 | ok |
| meetup:code-for-munster | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8064 | ok |
| meetup:spawnpoint | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 7904 | ok |
| meetup:maikers-ai-community | curated | 3 | 3 | 3 | 3 | 3 | 0 | 7840 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 1 | 0 | 0 | 0 | 0 | 8103 | ok |
| meetup:gdg-nuremberg | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 7874 | ok |
| meetup:it-security-kassel | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8059 | ok |
| meetup:wpmeetup-frankfurt | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:bitcoin-munich | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:pydata-berlin | curated | 2 | 2 | 2 | 2 | 2 | 0 | 336 | ok |
| meetup:ibmpoweraiberlin | curated | 2 | 2 | 2 | 2 | 2 | 0 | 5319 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8074 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8129 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 1 | 0 | 3817 | ok |
| aieventlist-stuttgart | curated | 2 | 2 | 2 | 2 | 2 | 0 | 5307 | ok |
| meetup:big-data-developers-in-berlin | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 7914 | ok |
| meetup:ibmpoweraifrankfurt | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 8019 | ok |
| meetup:big-data-developers-in-munich | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8023 | ok |
| meetup:ibm-powerai-dusseldorf | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8018 | ok |
| meetup:main-valley | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7751 | ok |
| meetup:azure-serverless-koln | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8020 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7985 | ok |
| meetup:berlinawsug | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8041 | ok |
| meetup:cologne-js | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7871 | ok |
| meetup:webwirtschaft | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7583 | ok |
| meetup:graphdb-dach | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 7878 | ok |
| meetup:nurnberg-aws-user-group | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:the-test-tribe-berlin | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 0 | ok |
| meetup:dortmund-ai-beavers | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 0 | ok |
| meetup:pydata-hamburg | curated | 1 | 1 | 1 | 1 | 0 | 0 | 1137 | ok |
| meetup:ai-professionals-munich | curated | 1 | 1 | 1 | 1 | 0 | 0 | 2116 | ok |
| meetup:ai-agenten-frankfurt | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:clickhouse-meetup-munich | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:berlinai | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7977 | ok |
| meetup:agentic-ai-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7477 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8048 | ok |
| meetup:ai-school-leipzig | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7973 | ok |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8042 | ok |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7955 | ok |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7749 | ok |
| meetup:awsughh | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:ai-transformation-camp | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| aieventlist-cologne | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4365 | ok |
| meetup:pydata-munchen | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1207 | ok |
| meetup:cybercologne-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8065 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:jug-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7680 | ok |
| meetup:gdg-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8040 | ok |
| meetup:net-user-group-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7979 | ok |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7996 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8015 | ok |
| meetup:hamburger-indie-treff | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:give-a-go | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7840 | ok |
| meetup:padagility | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7896 | ok |
| meetup:node-code-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7924 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8072 | ok |
| meetup:berlinbanktechnights | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8059 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:opentechschool-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7954 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8082 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7978 | ok |
| meetup:tech-talk-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7877 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:hackergarten-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:leaddev-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8047 | ok |
| meetup:audio-developer-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7869 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7977 | ok |
| meetup:robot-framework-usergroup-munsterland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7936 | ok |
| meetup:main-kinzig-nerds | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:rust-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7959 | ok |
| meetup:quality-engineering-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:do-dotnet | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7979 | ok |
| meetup:bergisches-entwicklerforum | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8038 | ok |
| meetup:cto-roundtable-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7985 | ok |
| meetup:tubingen-postgresql-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7770 | ok |
| meetup:42-shades-of-it | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:devops-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8208 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7981 | ok |
| meetup:react-berlin-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7977 | ok |
| meetup:webmontag-kassel | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7917 | ok |
| meetup:hannovr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:cybersecurity-stuttgart | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8008 | ok |
| meetup:aws-user-group-bodensee | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7996 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7789 | ok |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:auditing-ai-beyond-the-prompt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7991 | ok |
| meetup:aws-usergroup-munsterland | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8087 | ok |
| meetup:digitalhubms | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7978 | ok |
| meetup:phpug-rhein-neckar | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8039 | ok |
| meetup:docker-black-forest | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7892 | ok |
| meetup:ddd-muc | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8145 | ok |
| meetup:php-usergroup-dresden | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7991 | ok |
| meetup:aachen-maker-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8019 | ok |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7753 | ok |
| meetup:rethinking-ai-at-work | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7615 | ok |
| meetup:software-technology-meetup-pforzheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:gdg-hannover | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7986 | ok |
| meetup:bonn-bitcoin-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8016 | ok |
| meetup:scrumtisch-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:domain-driven-design-rhein-main | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8021 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7979 | ok |
| meetup:global-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7978 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8086 | ok |
| meetup:gamecreatorscologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7951 | ok |
| meetup:ki-klub-werder-havel | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7999 | ok |
| meetup:obi-tech-talks | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8026 | ok |
| meetup:big-data-and-ai-saxony | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7954 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7900 | ok |
| meetup:hamburg-powershell-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7982 | ok |
| meetup:azure-dev-munich | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7891 | ok |
| meetup:aws-user-group-mannheim | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7981 | ok |
| meetup:aws-usergroup-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:wordpress-meetup-dortmund | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8005 | ok |
| meetup:c-user-gruppe-aachen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7980 | ok |
| meetup:rustcologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7916 | ok |
| meetup:dusseldorf-wordpress-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8019 | ok |
| meetup:tech-kalinen-muensterland | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8040 | ok |
| meetup:identibeer-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8063 | ok |
| meetup:grafana-friends-nuremberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:identibeer | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:empowered-in-tech | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:aws-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:angular-ruhr | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:green-software-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3091 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6069 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7094 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7731 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7974 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7456 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:ai-agents-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7830 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7599 | empty |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 704 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1972 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2688 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3549 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5018 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5705 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6046 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6703 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6979 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7670 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7903 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8057 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7826 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7920 | empty |
| meetup:wpmeetup-potsdam | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7705 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:meetup-group-tfyvuydp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:scrum-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7766 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8106 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7895 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7856 | empty |
| meetup:owasp-cologne-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7893 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8063 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7943 | empty |
| meetup:tech-n-talk-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |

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
| Berlin | 85 | 82 | 3 |
| Other Germany | 67 | 63 | 4 |
| Munich | 44 | 43 | 1 |
| Hamburg | 37 | 33 | 4 |
| Unknown | 35 | 34 | 1 |
| Frankfurt | 19 | 19 | 0 |
| Cologne | 18 | 18 | 0 |
| Stuttgart | 8 | 8 | 0 |
| Online (DE) | 7 | 7 | 0 |

Places inside "Other Germany" (after dedupe): Leipzig 15, Nuremberg 11, Dortmund 6, Hanover 6, Karlsruhe 4, Heidelberg 4, Warendorf 4, Münster 3, Dresden 3, Freiburg 2, Chemnitz 2, Fürth 1, Kassel 1, Gelnhausen 1, Halle 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 825 |
| keyword | 514 |
| window | 415 |
| long | 4 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 11 | IBM Bob Coding Watch Party in Berlin & Online | meetup:ibmpoweraiberlin, meetup:big-data-developers-in-berlin, meetup:ibmpoweraifrankfurt, meetup:ibm-developers, hackevents-ai, hackevents-data |
| 7 | AI Coding Summit Berlin | meetup:berlinai, agentconfs, brainberg, hackevents-ai, aieventlist-berlin, aieventlist-europe |
| 6 | DevFest Munich 2026 - Munich Innovates: AI, Cloud & Beyond | meetup:gdg-munich, hackevents-ai, hackevents-data, brainberg, aieventlist-munich, aieventlist-europe |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | AI Builders Hamburg - Bring Your Own Laptop Edition - Dec 3 | meetup:aibuildersclub, hackevents-ai, hackevents-data, brainberg |
| 5 | #0XX Bastelrunde - Event Driven Development | meetup:lorawan-leipzig-usergroup, brainberg |
| 4 | Bob TV Episode 4: Why generic AI fails at mainframe scale - and what works | meetup:ibmpoweraiberlin, meetup:big-data-developers-in-berlin, meetup:ibmpoweraifrankfurt, meetup:ibm-developers |
| 4 | AI hackathon @ reply | meetup:maikers-ai-community, meetup:graphdb-dach, hackevents-ai, brainberg |
| 4 | Mit Agenten das Zuhause managen | meetup:agentic-ai-frankfurt, luma-frankfurt, hackevents-ai, brainberg |
| 4 | Kassel AI und Data Science Meetup | meetup:kassel-data-science-meetup, brainberg, hackevents-ai, hackevents-data |

## Failed or empty sources

- meetup:munich-datageeks: empty (0 items)
- meetup:data-ai-meetup-koln: empty (0 items)
- meetup:data-visualization-meetup-hamburg: empty (0 items)
- meetup:berlin-computer-vision-group: empty (0 items)
- meetup:berlin-women-in-machine-learning-and-data-science: empty (0 items)
- meetup:kaggle-berlin: empty (0 items)
- meetup:data-science-and-ai-frankfurt: empty (0 items)
- meetup:applydata-munich: empty (0 items)
- meetup:hamburg-data-science-meetup: empty (0 items)
- meetup:ai-agents-munich: empty (0 items)
- meetup:sovereign-ai-meetup-ulm: empty (0 items)
- meetup:artificial-intelligence-meetup-frankfurt: empty (0 items)
- meetup:fra_aws: empty (0 items)
- startupcity-hamburg: empty (0 items, 30 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch

## Meetup group discovery

- nurnberg-aws-user-group: ICS ok
- identibeer: ICS ok
- the-test-tribe-berlin: ICS ok
- empowered-in-tech: ICS ok
- dortmund-ai-beavers: ICS ok
- wpmeetup-frankfurt: ICS ok
- it-stammtisch-darmstadt: ICS ok
- aws-munich: ICS ok
- bitcoin-munich: ICS ok
- angular-ruhr: ICS ok
- green-software-hamburg: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 232 s.
