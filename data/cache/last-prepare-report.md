# Prepare run report

- Date: 2026-12-20 (window 120 days), mode: daily
- Feed sources: 352/353 reachable (100%), 6 disabled
- Totals: fetched 2592, in-window German 893, after keyword filter 410, after dedupe 303, known 295, new 8, sent to Claude 8, deferred by cap 0
- Ledger: 1024 entries, 3 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window DE = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window DE | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 25 | 25 | 25 | 23 | 0 | 227 | ok |
| brainberg | noisy | 239 | 153 | 42 | 42 | 14 | 0 | 2995 | ok |
| hackevents-ai | noisy | 202 | 161 | 128 | 127 | 89 | 0 | 731 | ok |
| aieventlist-europe | curated | 168 | 20 | 20 | 20 | 8 | 0 | 1010 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1064 | ok |
| deutschlandki | curated | 50 | 17 | 17 | 17 | 17 | 0 | 635 | ok |
| hackevents-data | noisy | 41 | 31 | 22 | 22 | 10 | 0 | 417 | ok |
| devevents | noisy | 34 | 6 | 0 | 0 | 0 | 0 | 346 | ok |
| luma-berlin | noisy | 24 | 24 | 3 | 3 | 3 | 0 | 445 | ok |
| lmu | noisy | 20 | 14 | 1 | 1 | 1 | 0 | 980 | ok |
| aieventlist-berlin | curated | 18 | 9 | 8 | 8 | 2 | 0 | 1148 | ok |
| bwcon | noisy | 18 | 8 | 5 | 5 | 5 | 0 | 785 | ok |
| gfw-warendorf | curated | 11 | 11 | 5 | 5 | 5 | 0 | 1512 | ok |
| meetup:munchen-ai-machine-learning-and-computer-vision-meetup | curated | 10 | 10 | 10 | 10 | 10 | 0 | 4911 | ok |
| meetup:ai-beavers | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8183 | ok |
| caiml | curated | 10 | 0 | 0 | 0 | 0 | 0 | 833 | ok |
| meetup:jug-bb | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 4251 | ok |
| meetup:silicon-allee-events | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8473 | ok |
| meetup:stuttgart-industrie-4-0-und-iot-meetup | noisy | 10 | 3 | 1 | 1 | 1 | 0 | 8159 | ok |
| meetup:heidelberg-makers-meetup | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 8237 | ok |
| meetup:game-developers-berlin | noisy | 10 | 5 | 0 | 0 | 0 | 0 | 8246 | ok |
| meetup:unternehmer-startups-meetup-rosenheim | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8191 | ok |
| meetup:uxchange | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8135 | ok |
| meetup:opentechschool-leipzig | noisy | 10 | 7 | 0 | 0 | 0 | 0 | 8456 | ok |
| meetup:hackergarten-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8343 | ok |
| meetup:leipzig-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8084 | ok |
| meetup:bitcoinkarlsruhe | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8188 | ok |
| meetup:spawnpoint | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 7942 | ok |
| meetup:softwerkskammer-luebeck | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8128 | ok |
| meetup:kubernetes-meetup-bielefeld | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8147 | ok |
| meetup:wpmeetup-stuttgart | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8107 | ok |
| meetup:gamedevmuc | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8178 | ok |
| meetup:berlin-wordpress-meetup | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8271 | ok |
| meetup:makercube | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8187 | ok |
| meetup:rust-berlin | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8122 | ok |
| meetup:leipzig-python-user-group | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8005 | ok |
| meetup:pycologne | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8042 | ok |
| meetup:freifunk-oberhausen | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8019 | ok |
| meetup:dresdenjs-io-javascript-user-group | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7958 | ok |
| meetup:lalug-landshuter-linux-user-group-stammtisch | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8152 | ok |
| meetup:emerging-tech-rhein-main-community | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8123 | ok |
| meetup:hamburg-c-net-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8274 | ok |
| meetup:lorawan-leipzig-usergroup | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 8083 | ok |
| meetup:it-agile-community-events | noisy | 10 | 10 | 1 | 1 | 1 | 0 | 7809 | ok |
| meetup:it-stammtisch-darmstadt | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:berlin-lean-coffee | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 8082 | ok |
| meetup:bitcoin-lab-berlin | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8162 | ok |
| meetup:ai-chill | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8173 | ok |
| meetup:nurnberg-wordpress-meetup | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8381 | ok |
| meetup:attraktor | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8168 | ok |
| meetup:ms-ignite-localhost | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8529 | ok |
| meetup:elab-makerspace | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 8186 | ok |
| meetup:prenzlauer-berg-software-engineers | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8302 | ok |
| meetup:rosenheim-bitcoin-stammtisch | noisy | 9 | 3 | 0 | 0 | 0 | 0 | 8158 | ok |
| meetup:chiemseebitcoinandblockchainmeetup | noisy | 9 | 4 | 0 | 0 | 0 | 0 | 8291 | ok |
| meetup:betreute-intelligenz | curated | 8 | 4 | 4 | 4 | 4 | 0 | 8258 | ok |
| luma-munich | noisy | 7 | 7 | 1 | 1 | 1 | 0 | 653 | ok |
| aieventlist-munich | curated | 7 | 4 | 4 | 4 | 1 | 0 | 1732 | ok |
| meetup:startup-factory-boost-network | noisy | 7 | 6 | 0 | 0 | 0 | 0 | 8190 | ok |
| meetup:pirateskills | curated | 6 | 4 | 4 | 4 | 4 | 0 | 8103 | ok |
| meetup:decentralized-trust-ruhrgebiet | noisy | 6 | 6 | 2 | 2 | 2 | 0 | 8099 | ok |
| meetup:aibuildersclub | noisy | 6 | 6 | 6 | 6 | 6 | 0 | 8147 | ok |
| meetup:it-freelancer-hamburg | noisy | 6 | 4 | 0 | 0 | 0 | 0 | 7941 | ok |
| meetup:artificial-intelligence-meetup-frankfurt | noisy | 5 | 2 | 2 | 2 | 2 | 0 | 8144 | ok |
| luma-hamburg | noisy | 5 | 5 | 2 | 2 | 2 | 0 | 1250 | ok |
| aieventlist-frankfurt | curated | 5 | 3 | 3 | 3 | 1 | 0 | 2688 | ok |
| meetup:muenster-macht-agil | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 8078 | ok |
| meetup:java-user-group-hannover | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 7609 | ok |
| meetup:bliss-speaker-series | curated | 4 | 4 | 4 | 4 | 4 | 0 | 8129 | ok |
| luma-frankfurt | noisy | 4 | 4 | 1 | 1 | 1 | 0 | 1997 | ok |
| meetup:erfurt-wordpress-meetup | noisy | 4 | 1 | 0 | 0 | 0 | 0 | 8089 | ok |
| meetup:ksug-in | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8062 | ok |
| meetup:extreme-tuesday-club-berlin-xtc-berlin | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8096 | ok |
| aieventlist-hamburg | curated | 3 | 2 | 2 | 2 | 0 | 0 | 3561 | ok |
| meetup:liberating-structures-user-group-rhein-main | noisy | 3 | 2 | 0 | 0 | 0 | 0 | 8031 | ok |
| meetup:cybersecurity-stuttgart | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 7926 | ok |
| meetup:ai-nights-nurnberg | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8085 | ok |
| meetup:prompting-lab | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8019 | ok |
| mcml | curated | 2 | 2 | 1 | 1 | 1 | 0 | 702 | ok |
| aieventlist-cologne | curated | 2 | 2 | 2 | 2 | 2 | 0 | 4409 | ok |
| aieventlist-stuttgart | curated | 2 | 1 | 1 | 1 | 0 | 0 | 5139 | ok |
| meetup:pass-usergroup-rhein-main | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8040 | ok |
| meetup:digital-craftsmanship-nordoberpfalz | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7749 | ok |
| meetup:meetup-group-tfyvuydp | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8083 | ok |
| meetup:code-for-munster | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8027 | ok |
| meetup:gdg-nuremberg | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8042 | ok |
| meetup:gamedevtreff-ruhrpott | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7929 | ok |
| meetup:it-security-kassel | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:wpmeetup-frankfurt | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8023 | ok |
| meetup:agentic-shift | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8000 | ok |
| meetup:bonner-ki-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8036 | ok |
| meetup:kassel-data-science-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8064 | ok |
| meetup:awsughh | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:azure-bonn-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8001 | ok |
| meetup:hannover-unity-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8085 | ok |
| meetup:wpmeetup-potsdam | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7969 | ok |
| meetup:berlindroid | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7954 | ok |
| meetup:scrum-user-group-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7815 | ok |
| meetup:lean-coffee-karlsruhe-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7957 | ok |
| meetup:frontend-meetup-freiburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:owasp-cologne-chapter | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7961 | ok |
| meetup:rewe-digital-events-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8024 | ok |
| meetup:hannover-python-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7977 | ok |
| meetup:tech-talk-karlsruhe | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7832 | ok |
| meetup:berlin-amazon-web-services-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7849 | ok |
| meetup:opencoffeeclub_hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8045 | ok |
| meetup:the-test-tribe-frankfurt-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7677 | ok |
| meetup:tubingen-postgresql-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8013 | ok |
| meetup:afterwork-meetup-berlin | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8022 | ok |
| meetup:dortmund-aws-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:codecentric-dortmund-tech-talk | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7994 | ok |
| meetup:berlinawsug | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8174 | ok |
| meetup:tech-n-talk-frankfurt | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8021 | ok |
| meetup:cologne-js | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8170 | ok |
| meetup:claude-meetup-frankfurt | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8016 | ok |
| meetup:bass-hb | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8010 | ok |
| meetup:ki-klub-werder-havel | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8039 | ok |
| meetup:purple-elbe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7931 | ok |
| meetup:nurnberg-aws-user-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8003 | ok |
| meetup:the-test-tribe-berlin | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8014 | ok |
| meetup:bitcoin-munich | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8056 | ok |
| meetup:gamedevtreff-rhein-main | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8020 | ok |
| meetup:ai-for-non-techies | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8023 | ok |
| meetup:bsd-user-group-dusseldorf-bsd-nrw | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8013 | ok |
| meetup:ai-builder-in-lulu-und-umgebung | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:aws-bonn | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8044 | ok |
| meetup:ms-cloud-collaboration-community-hannover-msccch | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8029 | ok |
| meetup:aws-user-group-dusseldorf | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8032 | ok |
| meetup:agentic-engineering-muenster | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8015 | ok |
| meetup:agile-leipzig | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8040 | ok |
| meetup:mucplusplus | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7979 | ok |
| meetup:jugstuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7999 | ok |
| meetup:azure-stuttgart | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7666 | ok |
| meetup:ulm-k8s | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8114 | ok |
| meetup:agentic-software-engineering-meetup-paderborn | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8024 | ok |
| meetup:agentic-ai-in-mannheim | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8009 | ok |
| meetup:aws-cologne | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8004 | ok |
| meetup:objektforumka | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8034 | ok |
| meetup:hamburger-ms-sql-server-usergroup-by-pass-deutschland-e-v | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8021 | ok |
| meetup:what-are-you-building | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:digitalwomennight | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8016 | ok |
| meetup:rosenheimer-new-work-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:nixos-hamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7459 | ok |
| meetup:aws-meetup-karlsruhe | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7964 | ok |
| meetup:muenchen-aiot-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7840 | ok |
| meetup:openclaw-munich | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7595 | ok |
| meetup:munchen-drupal-user-group-meetup | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8004 | ok |
| meetup:hamburg-hubspot-users-group-meetup-group | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7953 | ok |
| meetup:cppusergrouphamburg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7991 | ok |
| meetup:oose-events | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8038 | ok |
| meetup:pass-germany-regional-group-ruhrgebiet | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8023 | ok |
| meetup:agile-monday-nurnberg | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8034 | ok |
| meetup:pydata-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 293 | empty |
| meetup:pydata-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1124 | empty |
| meetup:ai-professionals-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2114 | empty |
| meetup:munich-datageeks | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3116 | empty |
| meetup:ibmpoweraiberlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5135 | empty |
| meetup:data-ai-meetup-koln | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6115 | empty |
| meetup:data-visualization-meetup-hamburg | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7115 | empty |
| meetup:berlin-computer-vision-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7829 | empty |
| meetup:berlin-women-in-machine-learning-and-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:kaggle-berlin | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:data-science-and-ai-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:applydata-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7225 | empty |
| meetup:maikers-ai-community | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:ai-agenten-frankfurt | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:hamburg-data-science-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8044 | empty |
| meetup:clickhouse-meetup-munich | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:berlinai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:ai-agents-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7900 | empty |
| meetup:agentic-ai-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7760 | empty |
| meetup:sovereign-ai-meetup-ulm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7892 | empty |
| meetup:ai-school-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:ai-cloud-innovation-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:heidelberg-knowledge-graph-ai-hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:munich-snowflake-data-cloud-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:beads-berlin-ecosystem-for-analytics-and-data-systems | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:pass-microsoft-data-platform-usergroup-rheinland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7775 | empty |
| meetup:fra_aws | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:ai-transformation-camp | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7844 | empty |
| eventbrite-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| eventbrite-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite answers HTTP 405 from GitHub Actions IPs and 429 locally, even with an honest User-Agent and 2 s spacing; not bypassing the block. Re-enable after checking again. |
| hessian-ai | curated | 0 | 0 | 0 | 0 | 0 | 1 | 996 | FAILED: not an iCalendar document |
| startupcity-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 670 | empty |
| meetup:pydata-munchen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 981 | empty |
| meetup:grafana-friends-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1966 | empty |
| meetup:producttank-nuernberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2615 | empty |
| meetup:tech-talk-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3562 | empty |
| meetup:owasp-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5023 | empty |
| meetup:wtm-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5604 | empty |
| meetup:producttank-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6005 | empty |
| meetup:azure-dusseldorf-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6588 | empty |
| meetup:openmates-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6990 | empty |
| meetup:inovex-meetup-erlangen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7611 | empty |
| meetup:big-data-developers-in-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7912 | empty |
| meetup:ibmpoweraifrankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:ibm-developers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8052 | empty |
| meetup:big-data-developers-in-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:ibm-powerai-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:cybercologne-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:jug-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7487 | empty |
| meetup:gdg-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7925 | empty |
| meetup:net-user-group-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:main-valley | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:isaqb-software-architektur-meetup-gruppe-fur-interessierte | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:berlin-software-engineering-leadership-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:django-cologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7941 | empty |
| meetup:mannheim-java-usergroup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:bochum-meetup-and-explore-the-community-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:hamburger-indie-treff | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:google-developers-group-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7814 | empty |
| meetup:give-a-go | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7816 | empty |
| meetup:checkmk-munich-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8067 | empty |
| meetup:devtalk-tk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7789 | empty |
| meetup:womentechmakershamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:meetup-group-pnulfhzz | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:prodot-insights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:padagility | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:cloud-native-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7949 | empty |
| meetup:meetup-group-igafblfy | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:cloud-native-night | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:leipzig-golang | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:nordic-coding | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:node-code-frankfurt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:rust-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:jug-nurnberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:le-software-craft-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:tech-talk-muenster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| meetup:opensource-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:berlinbanktechnights | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8069 | empty |
| meetup:berlincplusplus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:llvm-social-darmstadt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:aws-user-group-bergstrasse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:modern-work-munster | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:leaddev-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:gemeinsam-mit-ki-koeln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:php-user-group-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:elixir-ruhr-dev | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7892 | empty |
| meetup:lean-agile-sh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8196 | empty |
| meetup:bochum-network-security-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:tech-meetup-sauerland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:hack-the-box-meetup-leipzig-de | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:godot-stammtisch-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:leaddev-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:azure-serverless-koln | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:audio-developer-meetup-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7919 | empty |
| meetup:robot-framework-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:main-kinzig-nerds | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:rust-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7919 | empty |
| meetup:quality-engineering-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:do-dotnet | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7941 | empty |
| meetup:bergisches-entwicklerforum | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:cto-roundtable-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7974 | empty |
| meetup:42-shades-of-it | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:devops-freiburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:react-berlin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:webmontag-kassel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7871 | empty |
| meetup:hannovr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:aws-user-group-bodensee | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |
| meetup:cyberforum-e-v-karlsruhe-hightech-unternehmer-netzwerk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:auditing-ai-beyond-the-prompt | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8068 | empty |
| meetup:aws-usergroup-munsterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:digitalhubms | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:phpug-rhein-neckar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7891 | empty |
| meetup:docker-black-forest | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7872 | empty |
| meetup:ddd-muc | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:php-usergroup-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:aachen-maker-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:ccdd-conciso-coding-dojo-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7674 | empty |
| meetup:owasp-augsburg-chapter | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:rethinking-ai-at-work | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7453 | empty |
| meetup:software-technology-meetup-pforzheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:gdg-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:bonn-bitcoin-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:scrumtisch-bonn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:domain-driven-design-rhein-main | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:webwirtschaft | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7678 | empty |
| meetup:global-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7672 | empty |
| meetup:gamecreatorscologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8045 | empty |
| meetup:health-ai-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7893 | empty |
| meetup:obi-tech-talks | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8148 | empty |
| meetup:ai-knowledge-worker-meetup-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:big-data-and-ai-saxony | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:hamburg-powershell-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:azure-dev-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7803 | empty |
| meetup:aws-user-group-mannheim | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:aws-usergroup-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7921 | empty |
| meetup:frankfurt-ai-safety | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:wordpress-meetup-dortmund | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:c-user-gruppe-aachen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:rustcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:graphdb-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7895 | empty |
| meetup:dusseldorf-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:tech-kalinen-muensterland | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:identibeer-karlsruhe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7930 | empty |
| meetup:grafana-friends-nuremberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:identibeer | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7961 | empty |
| meetup:empowered-in-tech | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7828 | empty |
| meetup:dortmund-ai-beavers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8127 | empty |
| meetup:aws-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:angular-ruhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:green-software-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:microsoft-data-ai-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:elixir-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7905 | empty |
| meetup:startupdorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:ladies-that-ux-dusseldorf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7858 | empty |
| meetup:exchange-user-group-owl | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:applydata-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:munich-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:women-in-big-data-nrw | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:zam-open-source-contributors | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8048 | empty |
| meetup:java-user-group-munchen-jugm | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7970 | empty |
| meetup:codeforcologne | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8052 | empty |
| meetup:rust-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:berlin-ethereum-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7940 | empty |
| meetup:wordpress-meetup-bonn-wpbn | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:producttank-heidelberg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:ftug-frankfurt-typo3-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:nextreality | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:frankfurter-it-freelancer-runde | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:microservices-meetup-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7878 | empty |
| meetup:agile-wednesday-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:orclapex-oracle-apex-braunschweig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:kotlin-munich | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:agile-learning-lab-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:gamedev-xr-meetup-thuringen | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:rust-modern-systems-programming-in-leipzig | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:berlin-ai-tech-talk | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8045 | empty |
| meetup:claude-code-anonymous-bielefeld | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:munchen-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:aws-sbg-at-gisma-uni-of-appl-sci-berlin-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:elixir-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| meetup:agtech-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:hannover-gophers | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:hamburg-wordpress-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:agile-dresden | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:data-science-regensburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:berlin-microsoft-azure-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:ai-product-people-stuttgart | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:ai-beavers-kiel | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:owasp_muenchen_stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:aws-usergroup-hannover | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7740 | empty |
| meetup:cocoaheads_ac | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7826 | empty |
| meetup:owasp-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:frankfurt-am-main-kubernetes-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:kotlin-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:seo-meetup-hamburg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:flutter-dach | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:cocoaheads-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:web-and-wine | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:aws-sbg-at-paderborn-university-warburger-strasse-campus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:codecentric-berlin | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7959 | empty |
| meetup:cologne-rb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:owasp-hamburg-stammtisch | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:munich-rubyshift-ruby-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7817 | empty |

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
| Other Germany | 67 | 66 | 1 |
| Berlin | 63 | 59 | 4 |
| Hamburg | 59 | 59 | 0 |
| Munich | 38 | 37 | 1 |
| Unknown | 34 | 34 | 0 |
| Cologne | 19 | 19 | 0 |
| Frankfurt | 13 | 13 | 0 |
| Stuttgart | 7 | 7 | 0 |
| Online (DE) | 3 | 1 | 2 |

Places inside "Other Germany" (after dedupe): Nuremberg 10, Leipzig 9, Hanover 8, Warendorf 6, Münster 4, Heidelberg 3, Karlsruhe 3, Mannheim 3, Kassel 2, Regensburg 2, Dortmund 2, Paderborn 2, Dresden 2, Bremen 2, Essen 2

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1242 |
| keyword | 480 |
| window | 452 |
| long | 5 |
| excluded | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | DATA festival 2027 | deutschlandki, agentconfs, hackevents-ai, hackevents-data, aieventlist-munich, aieventlist-europe |
| 5 | Claude Meetup Januar | meetup:claude-meetup-frankfurt, hackevents-ai, brainberg, aieventlist-frankfurt, aieventlist-europe |
| 4 | AI Series: UCL - Robert McCarthy | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 3 | AI Series: Google DeepMind - Nenad Tomasev | meetup:bliss-speaker-series, hackevents-ai, aieventlist-berlin |
| 3 | AI Series: Anthropic - Pavel Izmailov | meetup:bliss-speaker-series, hackevents-ai, brainberg |
| 3 | Betreute Intelligenz in Erlangen bei Spirit Link (Newsflash + Barcamp) | meetup:betreute-intelligenz, brainberg, hackevents-ai |
| 3 | Vibe Coding Cologne / Let's learn AI assisted coding | meetup:pirateskills, hackevents-ai, brainberg |
| 3 | agentic coding studio | meetup:ai-beavers, brainberg, hackevents-ai |
| 3 | AI for Non-Techies · Let's go Vibe Coding! Deine eigene App mit Claude & ChatGPT | meetup:ai-for-non-techies, hackevents-ai, hackevents-data |
| 3 | KI in der Cloud: Agentic Ops und gutes Engineering | meetup:azure-stuttgart, hackevents-ai, brainberg |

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
- WARNING meetup:ai-agenten-frankfurt: returned zero items after 7 days of items
- WARNING meetup:ai-agents-munich: returned zero items after 7 days of items

## Notes

- Ledger/ health/ cache files written; elapsed 328 s.
- Vanished accepted events to remove (apply handles it): agentic-coding-studio-hamburg-2027, agentic-coding-studio-hamburg-2027-2027-01-16
