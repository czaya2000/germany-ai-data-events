# Prepare run report

- Date: 2026-12-18 (window 120 days), mode: daily
- Feed sources: 346/348 reachable (99%), 6 disabled
- Totals: fetched 2547, in-window German 874, after keyword filter 390, after dedupe 286, known 248, new 38, sent to Claude 38, deferred by cap 0
- Ledger: 925 entries, 78 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 25 | 25 | 25 | 25 | 0 | 133 | ok |
| brainberg | noisy | 234 | 148 | 41 | 41 | 12 | 0 | 2479 | ok |
| hackevents-ai | noisy | 196 | 155 | 124 | 123 | 85 | 0 | 353 | ok |
| aieventlist-europe | curated | 166 | 19 | 19 | 19 | 8 | 0 | 663 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1005 | ok |
| devevents | noisy | 44 | 6 | 3 | 3 | 2 | 0 | 103 | ok |
| hackevents-data | noisy | 41 | 31 | 22 | 22 | 10 | 0 | 788 | ok |
| luma-berlin | noisy | 25 | 25 | 2 | 2 | 2 | 0 | 140 | ok |
| lmu | noisy | 20 | 12 | 1 | 1 | 1 | 0 | 578 | ok |
| bwcon | noisy | 18 | 8 | 5 | 5 | 5 | 0 | 605 | ok |
| aieventlist-berlin | curated | 17 | 9 | 8 | 8 | 3 | 0 | 1112 | ok |
| luma-munich | noisy | 12 | 12 | 1 | 1 | 1 | 0 | 1057 | ok |
| gfw-warendorf | curated | 11 | 11 | 5 | 5 | 5 | 0 | 1468 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4844 | ok |
| meetup:ai-beavers | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8113 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 520 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4042 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8570 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 3 | 1 | 1 | 1 | 0 | 8125 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8316 | ok |
| meetup:game-developers-berlin | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8359 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8131 | ok |
| meetup:uxchange | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8148 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8560 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8338 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8188 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8143 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8049 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8171 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8162 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8169 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8271 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8106 | ok |
| meetup:rust-berlin | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8183 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7879 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8067 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8065 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8043 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8167 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7863 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 7958 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8084 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 7936 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7951 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8043 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8237 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8146 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8548 | ok |
| meetup:elab-makerspace | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8186 | ok |
| meetup:prenzlauer-berg-software-engineers | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8544 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 9 | 3 | 0 | 0 | 0 | 0 | 8142 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8274 | ok |
| meetup:betreute-intelligenz | curated | 8 | 4 | 4 | 4 | 4 | 0 | 8254 | ok |
| meetup:startup-factory-boost-network | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 8189 | ok |
| luma-hamburg | noisy | 7 | 7 | 3 | 3 | 2 | 0 | 1342 | ok |
| aieventlist-munich | curated | 7 | 4 | 4 | 4 | 1 | 0 | 2107 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8173 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 6 | 6 | 2 | 2 | 2 | 0 | 8019 | ok |
| meetup:aibuildersclub | noisy | 6 | 6 | 6 | 6 | 6 | 0 | 8255 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 8156 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 2 | 2 | 2 | 2 | 0 | 8103 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 2 | 0 | 2903 | ok |
| meetup:muenster-macht-agil | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 8089 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 7586 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8088 | ok |
| luma-frankfurt | noisy | 4 | 4 | 1 | 1 | 1 | 0 | 1900 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8061 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:cybersecurity-stuttgart | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8085 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8020 | ok |
| mcml | curated | 2 | 2 | 1 | 1 | 1 | 0 | 496 | ok |
| aieventlist-hamburg | curated | 2 | 1 | 1 | 1 | 0 | 0 | 3458 | ok |
| aieventlist-cologne | curated | 2 | 2 | 2 | 2 | 2 | 0 | 4150 | ok |
| aieventlist-stuttgart | curated | 2 | 1 | 1 | 1 | 0 | 0 | 4990 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8067 | ok |
| meetup:hannover-unity-meetup | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8105 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7682 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8002 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8000 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8055 | ok |
| meetup:it-security-kassel | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8020 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8057 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:bitcoin-munich | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8046 | ok |
| meetup:agentic-shift | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:ai-agenten-frankfurt | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8066 | ok |
| meetup:ai-agents-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7950 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7955 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8028 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:main-valley | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8217 | ok |
| meetup:wpmeetup-potsdam | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7957 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8057 | ok |
| meetup:scrum-user-group-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7826 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7919 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8127 | ok |
| meetup:owasp-cologne-chapter | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7999 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8125 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7956 | ok |
| meetup:godot-stammtisch-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7935 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7959 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7678 | ok |
| meetup:tubingen-postgresql-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7914 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7858 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7894 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8040 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8192 | ok |
| meetup:cologne-js | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7906 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8017 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:health-ai-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7876 | ok |
| meetup:ki-klub-werder-havel | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8022 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7788 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8041 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:dortmund-ai-beavers | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7789 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8165 | ok |
| meetup:agile-learning-lab-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8082 | ok |
| meetup:gamedev-xr-meetup-thuringen | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8065 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8045 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8002 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8007 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8046 | ok |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7981 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7976 | ok |
| meetup:mucplusplus | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7829 | ok |
| meetup:ulm-k8s | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7997 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7981 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7979 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8018 | ok |
| meetup:objektforumka | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7954 | ok |
| meetup:hamburger-ms-sql-server-usergroup-by-pass-deutschland-e-v | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:what-are-you-building | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8022 | ok |
| meetup:digitalwomennight | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8042 | ok |
| meetup:rosenheimer-new-work-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8022 | ok |
| meetup:nixos-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7685 | ok |
| meetup:aws-meetup-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:muenchen-aiot-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7814 | ok |
| meetup:openclaw-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7456 | ok |
| meetup:munchen-drupal-user-group-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:pydata-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 141 | empty |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1066 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2084 | empty |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3068 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5064 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6069 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7089 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7947 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7223 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7778 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7808 | empty |
| meetup:ai-school-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8081 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7785 | empty |
| meetup:awsughh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7939 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 708 | FAILED: not an iCalendar document |
| deutschlandki | curated | 0 | 0 | 0 | 0 | 0 | 1 | 4111 | FAILED: fetch failed |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 622 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 940 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1855 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2317 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2894 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4818 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5668 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5980 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6827 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7882 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:jug-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7492 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7879 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8043 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7782 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7790 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7807 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7684 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8065 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:padagility | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7895 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:node-code-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7831 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8104 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7897 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8065 | empty |
| meetup:tech-talk-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7829 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:azure-serverless-koln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8040 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7893 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7816 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7939 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8061 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8181 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7961 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7833 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7916 | empty |
| meetup:phpug-rhein-neckar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7857 | empty |
| meetup:ddd-muc | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:php-usergroup-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:aachen-maker-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8105 | empty |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7684 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7940 | empty |
| meetup:rethinking-ai-at-work | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7435 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8056 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8032 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7835 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7723 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8046 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7826 | empty |
| meetup:aws-user-group-mannheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:aws-usergroup-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8293 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:graphdb-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7791 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8216 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7866 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:angular-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:green-software-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7915 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:elixir-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7810 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7914 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:microservices-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7917 | empty |
| meetup:agile-wednesday-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:kotlin-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8123 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:claude-code-anonymous-bielefeld | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:munchen-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7933 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7900 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:agile-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:data-science-regensburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:berlin-microsoft-azure-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:ai-beavers-kiel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:owasp_muenchen_stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:aws-usergroup-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7810 | empty |
| meetup:cocoaheads_ac | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7934 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:flutter-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:cocoaheads-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8043 | empty |
| meetup:web-and-wine | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:codecentric-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:cologne-rb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:owasp-hamburg-stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:munich-rubyshift-ruby-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7829 | empty |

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
| Other Germany | 64 | 55 | 9 |
| Hamburg | 56 | 41 | 15 |
| Berlin | 55 | 50 | 5 |
| Munich | 39 | 33 | 6 |
| Unknown | 34 | 34 | 0 |
| Cologne | 17 | 16 | 1 |
| Frankfurt | 13 | 13 | 0 |
| Stuttgart | 7 | 5 | 2 |
| Online (DE) | 1 | 1 | 0 |

Places inside "Other Germany" (after dedupe): Nuremberg 9, Leipzig 9, Hanover 7, Warendorf 6, Münster 4, Dortmund 3, Paderborn 3, Mannheim 3, Kassel 2, Heidelberg 2, Regensburg 2, Karlsruhe 2, Bremen 2, Dresden 2, Essen 2

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1244 |
| keyword | 481 |
| window | 424 |
| long | 5 |
| excluded | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Claude Meetup Januar | meetup:claude-meetup-frankfurt, hackevents-ai, brainberg, aieventlist-frankfurt, aieventlist-europe |
| 5 | DATA festival Munich 2027 / Data & AI Event | agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 4 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 4 | build fridays - work on your startup alongside other founders (bring laptop) | meetup:ai-beavers, luma-hamburg, brainberg, hackevents-ai |
| 3 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, aieventlist-berlin |
| 3 | AI Series: Anthropic - Pavel Izmailov | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 3 | Betreute Intelligenz in Erlangen bei Spirit Link (Newsflash + Barcamp) | meetup:betreute-intelligenz, brainberg, hackevents-ai |
| 3 | Vibe Coding Cologne / Let's learn AI assisted coding | meetup:pirateskills, hackevents-ai, brainberg |
| 3 | AI Agenten Frankfurt - Christmas Market Walk | meetup:ai-agenten-frankfurt, hackevents-ai, brainberg |
| 3 | Agentic talks before Christmas | meetup:ai-agents-munich, hackevents-ai, brainberg |

## Failed or empty sources

- hessian-ai: FAILED (not an iCalendar document)
- deutschlandki: FAILED (fetch failed)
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
- meetup:hamburg-data-science-meetup: empty (0 items)
- meetup:clickhouse-meetup-munich: empty (0 items)
- meetup:berlinai: empty (0 items)
- meetup:agentic-ai-frankfurt: empty (0 items)
- meetup:sovereign-ai-meetup-ulm: empty (0 items)
- meetup:ai-school-leipzig: empty (0 items)
- meetup:ai-cloud-innovation-karlsruhe: empty (0 items)
- meetup:heidelberg-knowledge-graph-ai-hub: empty (0 items)
- meetup:munich-snowflake-data-cloud-meetup-group: empty (0 items)
- meetup:beads-berlin-ecosystem-for-analytics-and-data-systems: empty (0 items)
- meetup:pass-microsoft-data-platform-usergroup-rheinland: empty (0 items)
- meetup:awsughh: empty (0 items)
- meetup:fra_aws: empty (0 items)
- meetup:ai-transformation-camp: empty (0 items)
- startupcity-hamburg: empty (0 items, 15 raw) - feed items carry no event date (pubDate is the publish date); needs a per-page fetch
- WARNING meetup:munich-datageeks: returned zero items after 7 days of items
- WARNING meetup:ai-school-leipzig: returned zero items after 7 days of items
- WARNING meetup:jug-hamburg: returned zero items after 7 days of items
- WARNING meetup:padagility: returned zero items after 7 days of items
- WARNING meetup:ccdd-conciso-coding-dojo-dortmund: returned zero items after 7 days of items
- WARNING meetup:rethinking-ai-at-work: returned zero items after 7 days of items
- WARNING meetup:aws-user-group-mannheim: returned zero items after 7 days of items
- WARNING meetup:angular-ruhr: returned zero items after 7 days of items
- WARNING meetup:green-software-hamburg: returned zero items after 7 days of items
- WARNING meetup:elixir-hamburg: returned zero items after 7 days of items
- WARNING meetup:orclapex-oracle-apex-braunschweig: returned zero items after 7 days of items
- WARNING meetup:kotlin-munich: returned zero items after 7 days of items
- WARNING meetup:agile-dresden: returned zero items after 7 days of items
- WARNING meetup:cocoaheads_ac: returned zero items after 7 days of items

## Meetup group discovery

- munchen-drupal-user-group-meetup: ICS ok

## Notes

- Ledger/ health/ cache files written; elapsed 324 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
