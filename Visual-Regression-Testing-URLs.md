You can use the following lists of URLs for visual regression testing. You should run one test at a time, using the VPN so that if you are banned, you can disconnect and reconnect. 

**To create a new list of URLs using wp-cli:**
1. Clone the site you want to create URLs for into your sandbox.
1. SSH to the server.
1. cd to your sandbox's themes folder.
1. Run this wp-cli command, replacing `YOURSANDBOXSITEURL` with the site you want to create URLs for in your sandbox. `wp post list --post_type=bu-article --url=YOURSANDBOXSITEURL --fields=url --format=csv`

**To create a manually curated list of URLs by block used:**
1. Clone the site to your sandbox.
1. Log into WordPress.
1. In the Articles post type, search for the block name you want to test. You can use https://github.com/bu-ist/bu-blocks/blob/develop/src/block-support.js#L36-L53 to find the names of the blocks supported in this repo.
1. Add the URLs to each article you want to test here.

## Editorial (as of Feb 2020)

### editorial/aside
```
https://www.bu.edu/articles/2019/campaign-for-boston-university-timeline/
https://www.bu.edu/articles/2019/campaign-for-boston-university-faq/
https://www.bu.edu/articles/2020/geena-davis/
https://www.bu.edu/articles/2020/new-howard-thurman-center-tour/
https://www.bu.edu/articles/2019/racial-disparities-in-maternal-health/
```
### editorial-preset/aside
```
None found.
```
### bu/buniverse
```
https://www.bu.edu/articles/2019/making-mri-scans-faster/
https://www.bu.edu/articles/2019/massachusetts-ban-on-vaping-products/
https://www.bu.edu/articles/2019/how-to-carve-a-turkey/
https://www.bu.edu/articles/2020/mike-eruzione-making-of-a-miracle/
https://www.bu.edu/articles/2019/all-the-buzz-why-students-swarm-to-bu-beekeeping/
```
### bu/button
```
https://www.bu.edu/articles/2020/geena-davis/
https://www.bu.edu/articles/2019/bob-fishman/
```
### editorial/custom-html
```
https://www.bu.edu/articles/2020/decked-out-dorms-jordan-kreindler/
https://www.bu.edu/articles/2020/pov-the-100th-anniversary-of-prohibition-reminds-us-that-bans-rarely-work/
https://www.bu.edu/articles/2019/seasons-greetings/
https://www.bu.edu/articles/2019/transforming-research-at-boston-university/
```
### editorial/drawer
```
https://www.bu.edu/articles/2020/latest-bu-news-on-coronavirus/
https://www.bu.edu/articles/2019/shore-leave-boston-tiki-bar/
https://www.bu.edu/articles/2019/bu-launches-new-program-to-help-students-facing-hunger/
https://www.bu.edu/articles/2020/kara-nielsen-food-trend-spotter/
https://www.bu.edu/articles/2020/filling-a-local-news-void/
```
### editorial/headline
```
https://www.bu.edu/articles/2020/meet-bus-plant-parents/
https://www.bu.edu/articles/2020/data-science-jobs/
https://www.bu.edu/articles/2020/india-poppy-farms/
https://www.bu.edu/articles/2020/climate-policy-presidential-candidates-ranked/
https://www.bu.edu/articles/2020/tributes-winter-spring-2020/
```
### editorial/introparagraph
```
https://www.bu.edu/articles/2019/assaf-swissa-founder-and-creative-director-superdigital/
https://www.bu.edu/articles/2019/reacting-to-ben-shapiro-speech-at-bu/
https://www.bu.edu/articles/2019/one-year-later-bu-alum-reflects-on-covering-the-tree-of-life-massacre-and-winning-a-pulitzer-prize/
https://www.bu.edu/articles/2020/india-poppy-farms/
https://www.bu.edu/articles/2020/working-to-change-the-way-corporations-hire/
```
### bu/leadin
```
https://www.bu.edu/articles/2020/campus-public-artwork-kimber-chewning/
https://www.bu.edu/articles/2020/visualizing-the-heliosphere-merav-opher/
https://www.bu.edu/articles/2020/com-katzenberg-spielberg-short-form/
https://www.bu.edu/articles/2020/working-for-equity-in-boston-public-schools/
https://www.bu.edu/articles/2020/wheelock-college-human-development/
```
### editorial/listicle
```
https://www.bu.edu/articles/2020/grab-a-slice-national-pizza-day-is-sunday/
https://www.bu.edu/articles/2019/12-scientific-breakthroughs-2019/
https://www.bu.edu/articles/2019/boston-university-2019-social-media-highlights/
https://www.bu.edu/articles/2019/thrift-stores-boston/
https://www.bu.edu/articles/2019/get-your-licks-in-national-ice-cream-cone-day-is-sunday/
```
### editorial/modal
```
https://www.bu.edu/articles/2020/mike-eruzione-making-of-a-miracle/
https://www.bu.edu/articles/2019/making-primary-care-a-priority/
https://www.bu.edu/articles/2017/avrum-spira-janssen-pharmaceutical-companies/
https://www.bu.edu/articles/2020/geena-davis/
```
### editorial/photoessay
```
https://www.bu.edu/articles/2020/india-poppy-farms/
https://www.bu.edu/articles/2020/sedrick-huckaby-paintings/
https://www.bu.edu/articles/2020/love-and-courtship-terrier-style/
https://www.bu.edu/articles/2020/new-howard-thurman-center-tour/
https://www.bu.edu/articles/2020/cgs-lecturers-new-picture-book-introduces-young-readers-to-literary-classics/
```
### bu/pullquote
```
https://www.bu.edu/articles/2020/annie-leonard-bu-idea-conference/
https://www.bu.edu/articles/2020/listen-up-new-law-requires-massachusetts-drivers-to-use-phone-hands-free/
https://www.bu.edu/articles/2020/campus-public-artwork-kimber-chewning/
https://www.bu.edu/articles/2020/working-for-equity-in-boston-public-schools/
https://www.bu.edu/articles/2020/susan-mickey-brings-a-designers-eye-to-the-school-of-theatre/
```
### editorial/relatedstories
```
https://www.bu.edu/articles/2019/pov-why-a-formal-impeachment-inquiry-makes-sense/
https://www.bu.edu/articles/2019/pov-impeachment-inquiry-nothing-more-than-a-sham/
https://www.bu.edu/articles/2020/wheelock-college-human-development/

```
### bu/stats
```
https://www.bu.edu/articles/2019/campaign-for-bu-fundraising-statistics/
https://www.bu.edu/articles/2020/geena-davis/

```

## College of Communication (as of 4/8/22)
```
http://www.bu.edu/com/articles/the-intern-factor/
http://www.bu.edu/com/articles/back-to-the-big-screen/
http://www.bu.edu/com/articles/superheroes-run-in-the-family/
http://www.bu.edu/com/articles/calculating-media-influence/
http://www.bu.edu/com/articles/photojournalists-guzy-saddiqui-win-hugo-shong-award/
http://www.bu.edu/com/articles/an-article-of-faith/
http://www.bu.edu/com/articles/coms-hong-awarded-first-bu-center-grant-on-infectious-diseases/
http://www.bu.edu/com/articles/hitting-to-all-fields/
http://www.bu.edu/com/articles/protecting-tribal-lands/
http://www.bu.edu/com/articles/hometown-hockey/
http://www.bu.edu/com/articles/previewing-the-23rd-power-of-narrative-conference/
http://www.bu.edu/com/articles/survey-slim-majority-trust-media-hiding-huge-partisan-gap/
http://www.bu.edu/com/articles/the-fight-for-independent-news-in-ukraine/
http://www.bu.edu/com/articles/the-people-person/
http://www.bu.edu/com/articles/fascination-with-cultural-intelligence-leads-to-major-pr-fellowship/
http://www.bu.edu/com/articles/2021-faculty-favorites/
http://www.bu.edu/com/articles/live-from-the-capitol-hill-insurrection/
http://www.bu.edu/com/articles/2021-wbur-fellowship-internship-awarded/
http://www.bu.edu/com/articles/com-earns-spot-on-prnews-education-a-list/
http://www.bu.edu/com/articles/film-tv-grad-captures-virtual-reality-of-tokyo-olympics/
http://www.bu.edu/com/articles/spotlight-com-and-the-future-of-investigative-journalism/
http://www.bu.edu/com/articles/all-nighter-provides-pr-for-local-nonprofits/
http://www.bu.edu/com/articles/queer-eye-earns-com-alum-fourth-emmy/
http://www.bu.edu/com/articles/a-mini-hollywood-in-massachusetts/
http://www.bu.edu/com/articles/film-tv-at-com-makes-the-wraps-top-20/
http://www.bu.edu/com/articles/the-art-of-science-writing/
http://www.bu.edu/com/articles/in-pandemic-times-communicators-came-of-age-bellwether-survey-finds/
http://www.bu.edu/com/articles/student-research-safer-schools/
http://www.bu.edu/com/articles/bright-future-for-teen-reporter/
http://www.bu.edu/com/articles/grad-seminar-tackles-real-world-challenges/
http://www.bu.edu/com/articles/interns-living-out-their-dreams/
http://www.bu.edu/com/articles/new-director-to-build-on-research-centers-long-history/
http://www.bu.edu/com/articles/summer-school-for-video-storytellers/
http://www.bu.edu/com/articles/unity-platform/
http://www.bu.edu/com/articles/annual-accolades-2020-21-in-review/
http://www.bu.edu/com/articles/carmen-fields-tells-her-story/
http://www.bu.edu/com/articles/pulitzer-fellowships-awarded-to-com-sph-students/
http://www.bu.edu/com/articles/coms-leadership-team-grows/
http://www.bu.edu/com/articles/journalism-by-the-numbers/
http://www.bu.edu/com/articles/summer-reading-com-style/
http://www.bu.edu/com/articles/a-sustaining-vision-for-myanmar/
http://www.bu.edu/com/articles/butv10-wins-at-student-production-awards/
http://www.bu.edu/com/articles/sheffer-gould-win-top-com-faculty-awards/
http://www.bu.edu/com/articles/nineteen-seniors-receive-2021-blue-chip-awards-coms-top-undergrad-honor/
http://www.bu.edu/com/articles/first-dei-leadership-awards-announced/
http://www.bu.edu/com/articles/journalism-cs-students-contribute-to-murrow-winning-investigations/
http://www.bu.edu/com/articles/bu-connects-brings-terriers-together-for-personal-professional-networking/
http://www.bu.edu/com/articles/com-photojournalists-win-big-at-regional-contest/
http://www.bu.edu/com/articles/after-verdict-much-work-to-do/
http://www.bu.edu/com/articles/faith-in-films/
http://www.bu.edu/com/articles/pandemic-safety-campaign-takes-second-among-industry-titans/
http://www.bu.edu/com/articles/opposing-violence-against-asians-and-asian-americans/
http://www.bu.edu/com/articles/com-advertising-students-win-big-at-hatch-awards/
http://www.bu.edu/com/articles/how-to-fight-vaccine-misinformation/
http://www.bu.edu/com/articles/grant-to-help-com-cds-launches-justice-media-co-lab/
http://www.bu.edu/com/articles/norman-moyes-1931-2020/
http://www.bu.edu/com/articles/christopher-cakebread-1950-2020/
http://www.bu.edu/com/articles/an-election-like-no-other-journalists-share-final-thoughts/
http://www.bu.edu/com/articles/seeing-through-the-smoke/
http://www.bu.edu/com/articles/brain-games/
http://www.bu.edu/com/articles/no-ordinary-media-company-no-ordinary-time/
http://www.bu.edu/com/articles/com-star-rising-among-pr-pros/
http://www.bu.edu/com/articles/ftv-student-teaches-tech-to-young-generation/
http://www.bu.edu/com/articles/communicators-must-play-a-critical-role-going-forward/
http://www.bu.edu/com/articles/humor-and-honesty-help-fix-a-fractured-relationship-with-mom-and-dad/
http://www.bu.edu/com/articles/biometric-workshops-for-bu-researchers-go-online/
http://www.bu.edu/com/articles/com-advertising-students-excel-at-the-young-ones-creative-awards/
http://www.bu.edu/com/articles/students-keptcom-celebrate-after-challenging-semester/
http://www.bu.edu/com/articles/recipients-announced-for-inaugural-com-deans-awards-for-alumni-initiatives-and-innovation/
http://www.bu.edu/com/articles/braudis-waller-win-top-com-awards-for-faculty/
http://www.bu.edu/com/articles/nineteen-seniors-receive-blue-chip-awards-coms-top-undergraduate-honor/
http://www.bu.edu/com/articles/com-student-photographers-dominate-boston-awards-2/
http://www.bu.edu/com/articles/com-student-takes-first-in-national-pr-case-study-competition/
http://www.bu.edu/com/articles/report-for-america-picks-five-com-journalists/
http://www.bu.edu/com/articles/pulitzer-journalism-fellowships-awarded-to-com-sph-students/
http://www.bu.edu/com/articles/bus-redstones-film-festival-goes-virtual-for-40th-anniversary/
http://www.bu.edu/com/articles/laugh-therapy/
http://www.bu.edu/com/articles/keep-com-and-carry-on/
http://www.bu.edu/com/articles/com-announces-spring-slate-of-virtual-events/
http://www.bu.edu/com/articles/steve-kornacki-msnbcs-master-of-the-big-board/
http://www.bu.edu/com/articles/jelani-cobb-of-the-new-yorker-to-keynote-power-of-narrative-conference/
http://www.bu.edu/com/articles/revamped-screenwriting-mfa-offers-best-of-both-coasts/
http://www.bu.edu/com/articles/harold-burson/
http://www.bu.edu/com/articles/com-short-listed-for-top-pr-school-prize/
http://www.bu.edu/com/articles/meet-coms-first-doctoral-recipient-sarah-krongard/
http://www.bu.edu/com/articles/com-students-investigate-conflicts-of-interest-in-congressional-testimony/
http://www.bu.edu/com/articles/adlab-students-envision-the-future-of-talent/
http://www.bu.edu/com/articles/hatchawards/
http://www.bu.edu/com/articles/coms-bellwether-survey-pr-agencies-in-an-age-of-disruption/
http://www.bu.edu/com/articles/bob-fishman-is-ahead-of-the-game/
http://www.bu.edu/com/articles/a-summer-as-a-production-intern-at-the-today-show/
http://www.bu.edu/com/articles/mariette-dichristina-86-named-new-com-dean/
http://www.bu.edu/com/articles/advertising-students-win-at-2019-the-one-show/
http://www.bu.edu/com/articles/dean-fiedler-to-volunteer-with-booker-campaign/
http://www.bu.edu/com/articles/butv10-wins-three-top-awards-in-regional-competition/
http://www.bu.edu/com/articles/recent-television-grad-wins-screencraft-writers-summit-pitch-competition/
http://www.bu.edu/com/articles/gameofthrones/
http://www.bu.edu/com/articles/podcasting-partners-in-crime/
http://www.bu.edu/com/articles/tackling-communications-lack-of-diversity/
http://www.bu.edu/com/articles/in-search-of-great-narrative/
```

## School of Law (as of 4/8/22)
```
https://www.bu.edu/law/record/articles/2022/keeping-the-cameras-rolling/
https://www.bu.edu/law/record/articles/2022/a-mock-music-service-teaches-real-legal-skills/
https://www.bu.edu/law/record/articles/2022/at-the-leading-edge-of-tv-technology/
https://www.bu.edu/law/record/articles/2022/driven-to-support-survivors/
https://www.bu.edu/law/record/articles/2022/championing-russian-whistleblower/
https://www.bu.edu/law/record/articles/2022/a-double-dose-of-growth/
https://www.bu.edu/law/record/articles/2022/the-drama-of-legal-ideas/
https://www.bu.edu/law/record/articles/2022/from-tarts-to-tattoos/
https://www.bu.edu/law/record/articles/2022/access-fund/
https://www.bu.edu/law/record/articles/2022/serving-those-who-served-their-country/
https://www.bu.edu/law/record/articles/2021/weinstein-public-service/
https://www.bu.edu/law/record/articles/2021/bu-law-top-10-moments-2021/
https://www.bu.edu/law/record/articles/2021/a-common-cause-for-the-common-good/
https://www.bu.edu/law/record/articles/2021/paying-it-forward-for-lgbtqia-students/
https://www.bu.edu/law/record/articles/2021/immigrants-rights-win/
https://www.bu.edu/law/record/articles/2021/a-passion-for-public-service/
https://www.bu.edu/law/record/articles/2021/antiracist-research-and-policy/
https://www.bu.edu/law/record/articles/2021/eviction-crisis/
https://www.bu.edu/law/record/articles/2021/class-notes-fall-2021/
https://www.bu.edu/law/record/articles/2021/initiative-trains-new-antiracist-lawyers/
https://www.bu.edu/law/record/articles/2021/called-to-serve/
https://www.bu.edu/law/record/articles/2021/uplifting-neighborhoods/
https://www.bu.edu/law/record/articles/2021/confronting-extremism/
https://www.bu.edu/law/record/articles/2021/taxing-cryptocurrency/
https://www.bu.edu/law/record/articles/2021/mitrano-public-perspective/
https://www.bu.edu/law/record/articles/2021/september-11-what-we-traded/
https://www.bu.edu/law/record/articles/2021/still-casting-a-shadow/
https://www.bu.edu/law/record/articles/2021/welcome-back-bu-law/
https://www.bu.edu/law/record/articles/2021/welcome-new-faculty-and-administrators/
https://www.bu.edu/law/record/articles/2021/massachusetts-drug-convictions-overturned/
https://www.bu.edu/law/record/articles/2021/challenge-to-rule-barring-civil-rights-claims/
https://www.bu.edu/law/record/articles/2021/helen-fremont-memoirs/
https://www.bu.edu/law/record/articles/2021/masters-in-tax-law-graduates/
https://www.bu.edu/law/record/articles/2021/kristen-thorsness-olympic-rower/
https://www.bu.edu/law/record/articles/2021/welcoming-sahar-aziz-to-bu-law-as-kleh-visiting-professor/
https://www.bu.edu/law/record/articles/2021/snapchat-judgment-allows-free-speech-off-campus/
https://www.bu.edu/law/record/articles/2021/religious-liberty-for-government-contractors/
https://www.bu.edu/law/record/articles/2021/celebrating-john-riccardi/
https://www.bu.edu/law/record/articles/2021/the-next-generation-of-tax-pros/
https://www.bu.edu/law/record/articles/2021/dave-curran-esg-in-practice/
https://www.bu.edu/law/record/articles/2021/closing-the-wage-gap/
https://www.bu.edu/law/record/articles/2021/toward-equal-justice/
https://www.bu.edu/law/record/articles/2021/class-notes-spring-2021/
https://www.bu.edu/law/record/articles/2021/a-pandemic-year/
https://www.bu.edu/law/record/articles/2021/books-that-inspire/
https://www.bu.edu/law/record/articles/2021/heather-terrell-unearthing-womens-stories/
https://www.bu.edu/law/record/articles/2021/corporate-america-rethinks-its-purpose/
https://www.bu.edu/law/record/articles/2021/jennifer-oneil-argentina-debt-restructure/
https://www.bu.edu/law/record/articles/2021/climate-risk-and-corporate-responsibility/
https://www.bu.edu/law/record/articles/2021/celebrating-blsa-gala/
https://www.bu.edu/law/record/articles/2021/hands-on-experience-with-cannabis-law/
https://www.bu.edu/law/record/articles/2021/david-webber-shareholder-values/
https://www.bu.edu/law/record/articles/2021/scarlett-weyrick-transforming-title-ix/
https://www.bu.edu/law/record/articles/2021/thomas-burke-first-olympic-gold/
https://www.bu.edu/law/record/articles/2021/alan-feld-ruling-limits-holocaust-art-claims/
https://www.bu.edu/law/record/articles/2021/david-walker-c-suite-scholarship/
https://www.bu.edu/law/record/articles/2021/andrew-tran-close-encounters-with-whistleblower-law/
https://www.bu.edu/law/record/articles/2021/kyra-berasi-strengthening-global-health-through-policy/
https://www.bu.edu/law/record/articles/2021/bu-law-team-secures-release-for-immigrants-who-allege-abuse-by-doctor/
https://www.bu.edu/law/record/articles/2021/bria-stephens-lending-a-hand-to-small-business-owners/
https://www.bu.edu/law/record/articles/2021/a-great-summer-job/
https://www.bu.edu/law/record/articles/2021/a-community-effort/
https://www.bu.edu/law/record/articles/2021/a-life-changing-gift-and-lemonade/
https://www.bu.edu/law/record/articles/2021/karen-pita-loor-government-response-to-protests/
https://www.bu.edu/law/record/articles/2020/bu-law-top-10-moments-of-fall-2020/
https://www.bu.edu/law/record/articles/2020/the-sociological-realities-of-dating-shows/
https://www.bu.edu/law/record/articles/2020/clara-burrill-bruce-barriers-that-bend-but-dont-break/
https://www.bu.edu/law/record/articles/2020/dan-malasky-keeping-his-eye-on-the-ball/
https://www.bu.edu/law/record/articles/2020/building-a-more-diverse-legal-profession/
https://www.bu.edu/law/record/articles/2020/jack-beermann-presidential-transitions-and-midnight-regulations/
https://www.bu.edu/law/record/articles/2020/class-notes-fall-2020/
https://www.bu.edu/law/record/articles/2020/amanda-strachan-tainted-drugs-and-deadly-infections/
https://www.bu.edu/law/record/articles/2020/assessing-the-affordable-care-act/
https://www.bu.edu/law/record/articles/2020/adrian-guzman-how-advocacy-can-ease-an-epidemic/
https://www.bu.edu/law/record/articles/2020/andrea-okoro-assessing-risks-for-healthcare-clients/
https://www.bu.edu/law/record/articles/2020/healthcare-at-the-high-court-again/
https://www.bu.edu/law/record/articles/2020/confronting-the-problem-of-statelessness/
https://www.bu.edu/law/record/articles/2020/lisa-scales-battling-food-insecurity-and-a-pandemic/
https://www.bu.edu/law/record/articles/2020/honoring-judge-juan-r-torruella/
https://www.bu.edu/law/record/articles/2020/don-calloway-the-fight-for-fair-elections/
https://www.bu.edu/law/record/articles/2020/gretchen-bennett-ohio-primary/
https://www.bu.edu/law/record/articles/2020/in-a-class-of-their-own/
https://www.bu.edu/law/record/articles/2020/bu-law-faculty-issue-statement-in-support-of-black-lives/
https://www.bu.edu/law/record/articles/2020/delivering-on-organ-donation/
https://www.bu.edu/law/record/articles/2020/five-recent-books-from-bu-law-faculty/
https://www.bu.edu/law/record/articles/2020/laura-peabody-mass-general-brigham-response-to-the-covid-19-pandemic/
```

## School of Public Health (as of 4/8/22)
```
https://www.bu.edu/sph/news/articles/2022/integrating-behavioral-health-at-fqhcs-improves-access-treatment-for-children-of-color/
https://www.bu.edu/sph/news/articles/2022/less-seen-less-heard-upending-the-effects-of-systemic-racism-on-new-hampshires-educational-system/
https://www.bu.edu/sph/news/articles/2022/emerging-women-leaders-program-promotes-diversity-in-public-health-leadership/
https://www.bu.edu/sph/news/articles/2022/on-the-importance-of-supporting-lgbtq-rights-particularly-trans-rights/
https://www.bu.edu/sph/news/articles/2022/new-sph-scholarship-fund-celebrates-joel-lamsteins-legacy-at-jsi/
https://www.bu.edu/sph/news/articles/2022/racial-disparities-in-child-exposure-to-gun-violence-worsened-during-covid/
https://www.bu.edu/sph/news/articles/2022/public-health-beyond-band-aids/
https://www.bu.edu/sph/news/articles/2022/labor-economist-focuses-on-disparate-outcomes/
https://www.bu.edu/sph/news/articles/2022/a-healthier-world-is-one-without-war/
https://www.bu.edu/sph/news/articles/2022/practice-based-teaching-encompasses-all-of-think-teach-do/
https://www.bu.edu/sph/news/articles/2022/sph-rises-in-u-s-news-rankings-2/
https://www.bu.edu/sph/news/articles/2022/physicians-and-the-health-of-populations/
https://www.bu.edu/sph/news/articles/2022/war-and-health/
https://www.bu.edu/sph/news/articles/2022/racial-disparities-in-mass-covid-deaths-are-widest-among-younger-adults/
https://www.bu.edu/sph/news/articles/2022/learning-local-public-health/
https://www.bu.edu/sph/news/articles/2022/advocating-for-one-fair-wage/
https://www.bu.edu/sph/news/articles/2022/is-there-a-right-definition-of-pfas/
https://www.bu.edu/sph/news/articles/2022/viewpoint-natasha-dukach-and-cash-for-refugees/
https://www.bu.edu/sph/news/articles/2022/on-engaging-with-colleagues-from-sanctioned-countries/
https://www.bu.edu/sph/news/articles/2022/alum-is-brooklines-new-health-director/
https://www.bu.edu/sph/news/articles/2022/digital-toolbox-may-help-diagnose-dementia-earlier/
https://www.bu.edu/sph/news/articles/2022/how-to-keep-schools-open-during-covid/
https://www.bu.edu/sph/news/articles/2022/student-receives-civic-research-innovation-prize-from-metrolab-network/
https://www.bu.edu/sph/news/articles/2022/tackling-alcohol-and-substance-use-among-students/
https://www.bu.edu/sph/news/articles/2022/engaging-in-difficult-conversations/
https://www.bu.edu/sph/news/articles/2022/having-assets-may-protect-people-from-persistent-depression-during-covid/
https://www.bu.edu/sph/news/articles/2022/combatting-vaccine-hesitancy-by-tackling-disinformation-at-its-root/
https://www.bu.edu/sph/news/articles/2022/covid-19-vaccine-hesitancy-how-did-we-get-here-and-what-do-we-do-now/
https://www.bu.edu/sph/news/articles/2022/less-seen-less-heard-learning-from-incarcerated-and-formerly-incarcerated-women/
https://www.bu.edu/sph/news/articles/2022/alum-named-vice-president-of-community-health-and-equity-at-lifespan/
https://www.bu.edu/sph/news/articles/2022/what-war-means-for-the-health-of-populations/
https://www.bu.edu/sph/news/articles/2022/student-named-david-a-winston-health-policy-fellow/
https://www.bu.edu/sph/news/articles/2022/most-fqhcs-screen-for-social-risks-but-disparities-remain/
https://www.bu.edu/sph/news/articles/2022/mental-health-is-not-separate-from-physical-health/
https://www.bu.edu/sph/news/articles/2022/extreme-heat-linked-to-increase-in-mental-health-emergency-care/
https://www.bu.edu/sph/news/articles/2022/sph-introduces-ms-in-public-health-data-science/
https://www.bu.edu/sph/news/articles/2022/construction-workers-at-risk-of-exposing-families-to-many-toxic-metals/
https://www.bu.edu/sph/news/articles/2022/cdc-responds-to-professors-call-for-permanent-assessment-of-racial-discrimination-in-pregnancy-survey/
https://www.bu.edu/sph/news/articles/2022/fostering-community-and-support-through-wellness-initiatives/
https://www.bu.edu/sph/news/articles/2022/what-is-the-difference-between-pandemic-and-endemic/
https://www.bu.edu/sph/news/articles/2022/biostats-professor-hicks-lauded-for-love-of-mathematics/
https://www.bu.edu/sph/news/articles/2022/mental-health-panelists-to-discuss-trauma-ptsd-and-the-social-determinants-of-health/
https://www.bu.edu/sph/news/articles/2022/firearm-injuries-increased-during-first-year-of-covid-in-massachusetts/
https://www.bu.edu/sph/news/articles/2022/young-e-cigarette-users-develop-wheezing-other-respiratory-symptoms/
https://www.bu.edu/sph/news/articles/2022/activist-labs-new-clinics-teach-advocacy-skills-outside-of-the-classroom/
https://www.bu.edu/sph/news/articles/2022/alums-law-firm-helps-clients-resolve-injury-and-civil-rights-issues/
https://www.bu.edu/sph/news/articles/2022/alum-leads-human-services-company-named-among-top-100-women-led-businesses-in-mass/
https://www.bu.edu/sph/news/articles/2022/replacing-the-term-race-in-risk-predictions-for-heart-attacks-among-black-patients/
https://www.bu.edu/sph/news/articles/2022/should-the-unvaccinated-be-eligible-for-a-heart-transplant/
https://www.bu.edu/sph/news/articles/2022/students-have-power-in-numbers-and-ample-resources-to-accomplish-great-things/
https://www.bu.edu/sph/news/articles/2022/less-seen-less-heard-learning-from-adolescents/
https://www.bu.edu/sph/news/articles/2022/challenging-public-health-a-qa-with-rebecca-traister/
https://www.bu.edu/sph/news/articles/2022/severe-maternal-morbidity-substantially-underestimated-in-us/
https://www.bu.edu/sph/news/articles/2022/respecting-the-importance-of-a-diversity-of-perspectives/
https://www.bu.edu/sph/news/articles/2022/phx-announces-new-health-in-focus-film-festival/
https://www.bu.edu/sph/news/articles/2022/sph-launches-comprehensive-review-of-practice-activities/
https://www.bu.edu/sph/news/articles/2022/infant-deaths-from-rsv-are-much-higher-than-previously-known/
https://www.bu.edu/sph/news/articles/2022/sph-on-snl/
https://www.bu.edu/sph/news/articles/2022/sph-launches-deij-workshop-series-for-staff/
https://www.bu.edu/sph/news/articles/2022/in-memoriam-richard-saitz/
https://www.bu.edu/sph/news/articles/2022/new-cohort-of-student-leaders-selected-to-serve-on-school-wide-committees/
https://www.bu.edu/sph/news/articles/2022/covid-19-vaccines-do-not-cause-infertility/
https://www.bu.edu/sph/news/articles/2022/l-adrienne-cupples-in-memoriam/
https://www.bu.edu/sph/news/articles/2022/the-uncertain-path-to-a-holiday-reflections-on-mlk-day-2022/
https://www.bu.edu/sph/news/articles/2022/professors-new-book-explores-positive-and-negative-effects-of-pornography/
https://www.bu.edu/sph/news/articles/2022/covid-19-and-face-masks-your-questions-answered/
https://www.bu.edu/sph/news/articles/2022/advance-child-tax-credits-reduced-us-food-insufficiency-by-26-percent/
https://www.bu.edu/sph/news/articles/2022/university-of-florida-professor-michael-daniels-receives-l-adrienne-cupples-award/
https://www.bu.edu/sph/news/articles/2022/health-centers-are-improving-covid-19-vaccine-equity-among-people-of-color/
https://www.bu.edu/sph/news/articles/2022/students-social-emotional-and-mental-health-needs-must-be-prioritized/
https://www.bu.edu/sph/news/articles/2022/causes-for-hope-in-the-new-year/
https://www.bu.edu/sph/news/articles/2022/alums-honored-for-equity-and-justice-work-in-maternal-and-child-health/
https://www.bu.edu/sph/news/articles/2022/autism-screenings-in-early-intervention-services-can-increase-detection-by-60-percent/
```