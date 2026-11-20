# Iteration 4 – Team Prompt Log

**Team:** Team 8 (AZT) · **Project:** NurtureBites

This log records the prompts supplied by the team members for Iteration 4. Prompt wording is preserved from the submitted PDF, including spelling and line wrapping. Dates and times are KST unless noted.

[← AI Collaboration Report – Iteration 4](AI-Collaboration-Report---Iteration-4)

| Contributor | Entries |
| --- | --- |
| [Seoyeon Heo](#seoyeon-heo) | I4-SY-01–14 |
| [Haechan Jung](#haechan-jung) | I4-HC-01–23 |
| [Doyeon Kim](#doyeon-kim) | DY-01–03 |
| [Jaemin Kim](#jaemin-kim) | I4-JM-01–08 |

### Seoyeon Heo

Contributor:  (Seoyeon Heo)
Source and coverage:team-sessions(2).zip plus six supplied ChatGPT chat
PDFs. This contribution includes all six Codex sessions / 30 exported input
records (I4-SY-01–08) and 14 PDF-transcribed user turns (I4-SY-09–14).
The Codex export filter was November 7–19, 2026, with actual inputs
November 11–18 KST. PDF chat dates are unrecorded; their uploads do not
establish interaction dates. No Claude session is included. Other team
membersʼ entries remain outside this contribution.
Method: Findings use replies, relevant patches, and available command
results alongside the inputs. The 30 Codex text fields remain verbatim,
including typos, literal escapes, redactions, quoted question/reply
representations, and image markers; reviewer replies count as inputs. Their
models come from turn_context.model. PDF turns are explicitly marked as
transcriptions with source pages, wrapping/clipping notes, and missing
dates/models. They are not claimed to reconstruct unavailable original text
or tool transcripts. Assistant responses are summarized.
Evidence limits: Tests and configuration findings describe historical source
worktrees; no tests, builds, cloud settings, or current repository state were
revalidated for this report. The new PDFs do not establish script execution,
installed icon assets, successful native repairs, or published store copy.
Unsupported store-copy claims are review findings from comparing
sources, not corrections attributed to the user. No measured time savings or
unrecorded manual fixes are added. Ordinals refer to the corresponding
exported rollout-*.jsonl records.
**Contributor:** @ 허서연
#### I4-SY-01 · Release/CD planning and first interactive builds

Tool / recorded model: Codex / gpt-6.1-sol.
Source: Session 01a1ca89-2068-7812-97cc-cb63660aa7f5; codex/01a1ca89-2068-
7812-97cc-cb63660aa7f5/history.jsonl, records 1–4; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: I asked first about project-wide CD, then
narrowed to the client, the iOS bundle identifier, and first interactive
builds. Codex inspected the repository, identified existing backend
deployment files, and proposed an Android preview EAS workflow with
checks before building. It supplied app-identifier/signing/environment
setup instructions.
Evidence / review: The recorded git show later establishes that bc3fbd1
contains .github/workflows/client-deploy.yml, client/eas.json, app identifiers,
and the policy document. The early replies explicitly said the workflow
was proposed and no files/builds had been run; the export does not
establish that Codex authored every committed deployment setting.
References: rollout ordinals 35, 55, 65, 84, 420, 426, 429.
Lesson / limits: Build automation, upload, and store release are separate
outcomes. No successful cloud build, credential setup, or public release
is established in this entry.
Verbatim exported inputs (KST)

**P01 · 2026-11-11 21:16:05 KST · history record 1**

```text
how to configure a continuous deployment pipeline for this project?
```

**P02 · 2026-11-11 21:17:37 KST · history record 2**

```text
explain how to add client CD pipeline
```

**P03 · 2026-11-11 21:49:12 KST · history record 3**

```text
how to set bundleIdentifier of ios to "com.nurturebites.ios"?
```

**P04 · 2026-11-11 21:51:14 KST · history record 4**

```text
how to complete one interactive build for each target platform?
```
#### I4-SY-02 · English privacy-policy draft and operating-policy

choices
Tool / recorded model: Codex / gpt-6.1-sol.
Source: Session 01a1ca89-2068-7812-97cc-cb63660aa7f5; codex/01a1ca89-2068-
7812-97cc-cb63660aa7f5/history.jsonl, records 5–11; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: I requested a deployment privacy policy, supplied
operator/contact/audience/reviewer details, asked for English, removed
redundant placeholders, provided the deletion-form URL, and approved
proposed values. Codex wrote docs/privacy-policy.md, distinguishing on-
device photos from server-stored paths and identifying AI data transfer
in the implementation. It set document values of seven days for backup
expiry/deletion processing, 30 days for operational logs, 90 days for
resolved support/form records, and caregiver accounts aged 18+.
Evidence / review: Recorded file patches, whitespace checks, and
assertions confirm the document edits; the file appears in bc3fbd1.
References: rollout ordinals 158–173, 184–215, 233–243, 263–270. My
“apply the suggestions” approved document choices.
Lesson / limits: Drafting text did not configure AWS, Google Forms, AI-
provider retention, or age enforcement. Provider details remained
unresolved, and the formʼs contents/public accessibility were not
verified. This is evidence of policy drafting and human decisions, not
proof of legal/store compliance. No manual code repair is recorded.
Verbatim exported inputs (KST)

**P01 · 2026-11-12 10:47:56 KST · history record 5**

```text
nurturebites 에  대한  실질적인  배포를  위한  android / ios 정책에  모두  맞는  개인정보처리방침
마크다운을  생성해줘
```

**P02 · 2026-11-12 10:49:29 KST · history record 6**

```text
> 개인정보처리방침에  사용할  운영  주체명 · 개인정보  문의  이메일 · 서비스  대상  국가와  이용자  연령 ,
AI 작성  이력에  적을  리뷰어  이름을  알려주세요 . 미정인  항목은  ‘ 미정 ’ 으로  답해주셔도  됩니다 .
운영  주체명  : 서울대학교  소프트웨어  개발의  원리와  실습  과목  8 조 , 김도연  김재민  정해찬  허서
연
개인정보  문의  이메일  : [REDACTED:email]
서비스  대상  국가  : 영어권  국가
이용자  연령  : 전연령  대상
리뷰어  : Seoyeon Heo
```

**P03 · 2026-11-12 10:49:46 KST · history record 7**

```text
본문을  영어로  작성해줘
```

**P04 · 2026-11-12 12:00:12 KST · history record 8**

```text
TO CONFIRM 중에  불필요한부분은  삭제해줘
```

**P05 · 2026-11-12 12:01:35 KST · history record 9**

```text
변경사항이  반영됐는지  다시  . ㅎㅘㄱ인해줘
```

**P06 · 2026-11-12 12:13:41 KST · history record 10**

```text
https://docs.google.com/forms/d/e/1FAIpQLSe9Og5lM9Ab2BwP34J3olsUTffhNVmB18HA7xJ
kCYBEaeifeA/viewform <- put this link for account deletion request form, and su
ggest inputs for TO BE CONFIRMED because I have no idea how to fill them in. Sk
ip those that are unnecessary/
```

**P07 · 2026-11-12 12:15:03 KST · history record 11**

```text
apply the suggestions
```
#### I4-SY-03 · Policy entry points, disabled tutorial, and PR

description
Tool / recorded model: Codex / gpt-6.1-sol.
Source: Session 01a1ca89-2068-7812-97cc-cb63660aa7f5; codex/01a1ca89-2068-
7812-97cc-cb63660aa7f5/history.jsonl, records 12–14; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: I supplied the public policy URL and asked to
connect it in the mobile app, disabled the unimplemented tutorial, and
requested a PR description for three commits. Codex created
client/src/util/links.ts and client/src/components/ExternalLink.tsx; it
connected My Page, onboarding details, and the meal-photo privacy
sheet, with link-opening failure feedback and details separated from the
consent checkbox.
Evidence / review:d5b7638 records the link integration; 46137e3
disables/dims the tutorial and removes its arrow. A test initially could not
load the new native link module; Codex added an expo-linking mock to
client/tests/unit/abc-design-ui.test.cjs. The recorded full suite then passed
361 tests, with lint/type checks also passing. References: rollout ordinals
310–367, 392–407, 418–429.
Lesson / limits: The PR description summarizes inspected commits; it
does not establish authorship of every hunk. Passing tests with a
mocked native module does not verify browser switching on a physical
phone. No actual device link check is recorded.
Verbatim exported inputs (KST)

**P01 · 2026-11-12 12:23:39 KST · history record 12**

```text
https://her-she-y-personal.notion.site/NurtureBites-Privacy-Policy-12d582b3bbeb
82d4956b81c39e2064d5?source=copy_link 이  링크를  실제  코드베이스에  연결해줄  수  있어 ?
모바일  앱에서  개인정보처리방침  세부보기  뭐  그런거  누르면  이  링크로  가게끔
```

**P02 · 2026-11-12 15:25:15 KST · history record 13**

```text
disable the 'tutorial' button for now as it leads to nothing yet
```

**P03 · 2026-11-12 16:40:56 KST · history record 14**

```text
커밋  bc3fbd1f97806a5060ada7e0453ff829829bbdbc d5b763853c5edf2a6e6eeedc514163a31
0b5ca15 46137e387a6f6ee1ca892d0314647174bbe651dc 에  대한  PR 설명을  작성해줘
```
#### I4-SY-04 · Repository-based external-service inventory and APK

guidance
Tool / recorded model: Codex / gpt-6-luna.
Source: Session 01a1e2b2-08d3-7973-b45c-8076ff014917; codex/01a1e2b2-08d3-
7973-b45c-8076ff014917/history.jsonl, records 1–3; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: The initial answer explained the external-services
question without identifying this appʼs dependencies. I revised the
instruction to “inspect the project's configuration and code”. Codex then
inspected manifests, server settings, API integration, and deployment
configuration and listed OpenRouter/OpenAI, AWS, GitHub Actions, and
Expo/EAS. It distinguished the teamʼs own authentication from external
social sign-in.
Evidence / review: The historical reply points to a configured
recommendation model openai/gpt-6-luna; this is the appʼs model setting,
separate from the assistant model recorded above. For the APK
question, Codex read client/eas.json and gave the Android preview build
command, distinguishing it from a production bundle. References: rollout
ordinals 14, 24–57, 71–85.
Lesson / limits: The explicit inspection prompt turned a generic
explanation into a repository-specific answer. The APK command was
advice, not a build execution. External services and live production
settings were not independently re-audited for this report.
Verbatim exported inputs (KST)

**P01 · 2026-11-16 13:51:26 KST · history record 1**

```text
what is the 4. A list of the external services, tools, or platforms the app use
s to deliver its core functionality (for example, data providers, authenticatio
n services, payment processors, or AI services) ?
```

**P02 · 2026-11-16 13:57:00 KST · history record 2**

```text
inspect the project's configuration and code
```

**P03 · 2026-11-17 14:40:51 KST · history record 3**

```text
how to make an apk file for this project?
```
#### I4-SY-05 · Narrowing TestFlight connection advice to Xcode

Archive
Tool / recorded model: Codex / gpt-6.1-terra.
Source: Session 01a1edeb-7248-7773-b706-c229088e03dd; codex/01a1edeb-7248-
7773-b706-c229088e03dd/history.jsonl, records 1–2; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: I reported a TestFlight error using a screenshot,
then clarified that I had archived through Xcode. Codex inspected API-
host fallback and Xcode bundling configuration. Its first reply reported a
healthy deployment endpoint but said the installed buildʼs API URL was
unknown. After my clarification, it suggested exporting
EXPO_PUBLIC_API_URL from client/ios/.xcode.env.local, then rebuilding and
uploading a fresh archive.
Evidence / review: References: rollout ordinals 15–51 and 63–73. The
build-method clarification changed the advice from generic EAS/build-
environment checks to the Xcode path.
Lesson / limits: This session made no repair to the installed binary and
records no successful follow-up login. Missing API configuration
remained a hypothesis. The export retains an image marker/path, not an
independently reviewable screenshot file; its pixels have not been
reconstructed for this log.
Verbatim exported inputs (KST)

**P01 · 2026-11-18 18:13:48 KST · history record 1**

```text
[Image #1] testflight 에서  이렇게  뜨는데
```

**P02 · 2026-11-18 18:14:38 KST · history record 2**

```text
xcode 에서  archive 했어
```
#### I4-SY-06 · Replacing the splash title with the app icon

Tool / recorded model: Codex / gpt-6.1-terra.
Source: Session 01a1edf2-05b6-7460-981c-bbb79d9727f8; codex/01a1edf2-05b6-
7460-981c-bbb79d9727f8/history.jsonl, records 1–2; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: I requested client/assets/icon.png in place of the
central “client” text and supplied my reviewer name. Codex installed
expo-splash-screen and ultimately configured the plugin in
client/app.config.js with image width 200 and background #F0F7FF.
Evidence / review: The install reported that it could not automatically
write dynamic configuration. Codex initially edited app.json, then moved
the effective plugin configuration to app.config.js. Recorded lint, type
checks, and expo config --type prebuild passed. References: rollout
ordinals 101–116, 134–159, 165–176. The source adds AI history markers
naming Seoyeon Heo and dated 2026-11-18.
Lesson / limits: A resolved Expo configuration is not a rendered native
splash test. A new native build and release-device check remained
necessary. The log does not record visual confirmation or a hand-written
correction by me.
Verbatim exported inputs (KST)

**P01 · 2026-11-18 18:18:29 KST · history record 1**

```text
splash 화면  중앙에  아이콘을  현재  [Image #1] 로  바꾸고  싶은데  현재  'client' 글씨  대신
```

**P02 · 2026-11-18 18:24:08 KST · history record 2**

### Seoyeon Heo

#### I4-SY-07 · Optional ingredients, slider markers, and release-

layout feedback
Tool / recorded model: Codex / gpt-6.1-terra.
Source: Session 01a1edfd-3561-7e52-ba08-1495eb482db0; codex/01a1edfd-3561-
7e52-ba08-1495eb482db0/history.jsonl, records 1–4; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: Codex added the localized Optional label in
client/src/components/MealFoodEditorDialog.tsx (78a3207). I then requested
acceptance-bar breakpoint markers; Codex introduced opt-in showTicks
in client/src/components/AcceptanceSlider.tsx and enabled it in the dialog
(6352bfa). My Expo/TestFlight screenshot comparison led to explicit
title/button widths and line heights in
client/src/features/onboarding/screens/entryStyles.ts (850c951).
Evidence / review: References: rollout ordinals 47–89, 107–142, 191–207;
these commit subjects appear in the subsequent sessionʼs git log
output (I4-SY-08, ordinal 272). Lint and type checks passed using
installed local tools; the agent reported Node-version warnings. No full
test suite was run in this session.
Failure / limits: The marker patch moved the fill from inside a Fragment
to a direct track child. An existing testʼs old selector failed in I4-SY-08;
lint/type checks had missed that regression. The screenshot-based
layout change was not verified in a new TestFlight build, and the export
does not establish that the compared screenshots used identical
code/build versions.
Verbatim exported inputs (KST)

**P01 · 2026-11-18 18:29:32 KST · history record 1**

```text
in the Add food item dialog, add 'Optional' label for the Ingredients as well
```

**P02 · 2026-11-18 18:29:54 KST · history record 2**

```text
> What name should I use as the reviewer in the required AI change history?
```

### Seoyeon Heo

**P03 · 2026-11-18 18:34:05 KST · history record 3**

```text
in the client/src/components/MealFoodEditorDialog.tsx , add vertical sticks to
the breakpoints of the acceptance bar.
```

**P04 · 2026-11-18 18:43:37 KST · history record 4**

```text
[Image #1] 시작  이미지가  expo 에서는  이런데  testflight 에서는  [Image #2] 이렇게  보여
```
#### I4-SY-08 · Safe Food duplicates, slider-test repair, and CI lockfile

diagnosis
Tool / recorded model: Codex / gpt-6.1-terra.
Source: Session 01a1ee0f-f890-7931-bd17-68d8e5e009e4; codex/01a1ee0f-f890-
7931-bd17-68d8e5e009e4/history.jsonl, records 1–5; corresponding exported
rollout-*.jsonl in the same directory.
Context and outcome: I requested duplicate prevention when Safe Food
properties match. Codex compared trimmed name, preparation, and
presentationNote, excluding generated IDs. It passed existing foods into
the button rule and repeated the guard inside the functional state update
in client/src/features/onboarding/OnboardingProvider.tsx (7d2a47f).
Test failure and prompt refinement: The recorded full suite had 441/442
passes. I asked why acceptance-slider failed, then explicitly requested that
its element lookup match the current structure. In
client/tests/unit/acceptance-slider.test.cjs, Codex changed
track.props.children.props.children[0] to track.props.children[0] (8893c3c); all
six slider tests passed. This repairs a stale assertion after the earlier AI
JSX edit rather than establishing a slider interaction defect. References:
rollout ordinals 44–102, 117–158.
Separate CI problem: After “fix CI test results”, the agent retrieved the
failed PR #42 job logs. npm ci --ignore-scripts stopped before tests with
missing @emnapi/core@1.11.3 and @emnapi/runtime@1.11.3 lockfile entries. An
initial lockfile update did not resolve the discrepancy; the agent matched
CIʼs npm 11.12.1, regenerated client/package-lock.json, and recorded a
successful install dry run plus 442/442 local tests. References: rollout
ordinals 208–353.
Lesson / limits: Remote CI was not rerun. Existing-suite passes do not
replace a targeted duplicate/rapid-tap test or device check; no new
deduplication-specific test is recorded. I directed the repairs, while
Codex made the edits. No elapsed time saving is established.
Verbatim exported inputs (KST)

**P01 · 2026-11-18 18:50:18 KST · history record 1**

```text
Onboarding 에서  Safe Food 추가할때  Safe Food Object 의  모든  property 값이  기존에  추가
된  Safe Food 와  같으면  중복으로  판단해서  중복  입력은  안  되도록  해줘
```

**P02 · 2026-11-18 18:50:38 KST · history record 2**

```text
> 변경  파일에  기록할  리뷰어  이름을  알려주세요 .
```

### Seoyeon Heo

**P03 · 2026-11-18 19:00:37 KST · history record 3**

```text
acceptance-slider 은  왜  실패한거야
```

**P04 · 2026-11-18 19:06:59 KST · history record 4**

```text
테스트의  요소  탐색  경로가  현재와  맞게  해줘
```

**P05 · 2026-11-18 19:15:00 KST · history record 5**

```text
fix CI test results
Additional ChatGPT histories from supplied PDFs
The six entries below supplement I4-SY-01–08 with 14 PDF-transcribed
user turns. Their chat dates and exact models are not recorded in the
supplied PDFs; upload/export dates and dates inside pasted source are not
substituted. Page numbers are one-based PDF pages.
Transcription convention: User wording, typos, terminal failures, and
visible code fragments are retained. PDF page wrapping is preserved and
left-margin spacing is normalized for readability; original typed whitespace
cannot be recovered. Interface labels/timing are excluded from typed
prompts except the explicitly identified Google Drive app-chip text.
Screenshots are recorded as attachment context, not recreated prompts. In
```
Note: I4-SY-09 P02, the three page fragments belong to one user turn; clipped.

right-edge text has not been guessed. Assistant outputs below are
summaries rather than full transcripts.
#### I4-SY-09 · Black-screen diagnosis from a warning and pasted

Expo configuration
Tool / model / date: ChatGPT / exact model unrecorded / chat date
unrecorded in PDF.
Source:Expo Xcode Black Screen Fix.pdf, pp. 1–6.
Context / output: I supplied an Xcode black-screen screenshot, then
pasted app.json and the Android path-normalization app.config.js.
ChatGPT prioritized the UIScene warning and proposed a version-
dependent scene-support plugin/prebuild path. Its follow-up noted that
dynamic configuration must preserve the plugin and recommended
checking the effective Expo config.
Review / limits: This was advice based on the screenshot and pasted
text, not a repository edit or demonstrated root cause. Neither a
successful rebuild nor a resolved black screen is recorded. The
assistantʼs own answer distinguishes SDK 57 conditions from SDK 58
default support; the supplied prompt does not show package.json proving
which applies. The separately supplied Codex records show SDK 58 in
their worktree (I4-SY-06); without a dated state match, they do not
establish this chatʼs SDK. The pasted “2026-11-03” comment dates code
attribution, not this conversation. Several code lines are visibly cut off at
the PDFʼs right edge (pp. 2–4); they are retained below as visible
fragments, with no inferred completion.
User inputs — PDF transcription

**P01 · source PDF p. 1**

```text
in an app built with expo, trying to run the app with XCode results
in this : and the app doesn't run and only shows a black screen
```

**P02 · source PDF pp. 2–4**

```text
Visible fragment from PDF p. 2 (same user turn)
{
"expo": {
"name": "client",
"slug": "client",
"scheme": "nurturebites",
"version": "1.0.0",
"orientation": "portrait",
"icon": "./assets/icon.png",
"userInterfaceStyle": "light",
"ios": {
"bundleIdentifier": "com.nurturebites.ios",
"supportsTablet": true,
"config": {
"usesNonExemptEncryption": false
},
"infoPlist": {
"CFBundleLocalizations": [
"ko",
"en"
]
}
},
"android": {
"adaptiveIcon": {
"backgroundColor": "#E6F4FE",
"foregroundImage": "./assets/android-icon
Visible fragment from PDF p. 3 (same user turn)
"backgroundImage": "./assets/android-icon
"monochromeImage": "./assets/android-icon
},
"predictiveBackGestureEnabled": false,
"package": "com.nurturebites.android"
},
"web": {
"favicon": "./assets/favicon.png"
},
"plugins": [
"expo-router",
"expo-status-bar",
"expo-font",
"expo-image",
[
"expo-image-picker",
{
"microphonePermission": false
}
],
[
"expo-secure-store",
{
"configureAndroidBackup": true
}
],
"@react-native-community/datetimepicker"
],
"extra": {
"router": {
"asyncRoutes": {
"web": true
}
},
"eas": {
"projectId": "ebd087d1-469b-49ee-8c2d-34b
}
},
"owner": "her_she_y"
}
}
Visible fragment from PDF p. 4 (same user turn)
// AI-generated with GPT-6, 2026-11-03, reviewed
// Changed: Android      번들  및  네이티브  모듈의  한글  경로  통일
const { withAppBuildGradle, withSettingsGradle }
module.exports = ({ config }) => {
config = withSettingsGradle(config, (androidCon
const marker = "// Normalize macOS project pa
if (!androidConfig.modResults.contents.includ
androidConfig.modResults.contents += `
${marker}
if (System.getProperty("os.name").toLowerCase().c
rootProject.children.each { descriptor ->
descriptor.projectDir = new File(java.tex
descriptor.projectDir.absolutePath, j
}
}
`;
}
return androidConfig;
});
return withAppBuildGradle(config, (androidConfi
const original = "require('expo/scripts/resol
const canonical = "process.argv[1] = require(
+ original;
const contents = androidConfig.modResults.con
// macOS Java paths can be NFC while Node's c
// Resolve through the filesystem before Expo
if (!contents.includes(canonical)) {
if (!contents.includes(original)) {
throw new Error('Expo Android entry resol
}
androidConfig.modResults.contents = content
}
return androidConfig;
});
};
```
#### I4-SY-10 · Deletion-form request and an Apps Script fallback

Tool / model / date: ChatGPT / exact model unrecorded / chat date
unrecorded in PDF.
Source:Google 계정  삭제  폼  ge ⻢会 .pdf, pp. 1.
Context / output: I asked ChatGPT, with the Google Drive app selected,
to create a public account-deletion request Form. It explicitly said it
could not create a live Form through that connection and provided
NurtureBites_Deletion_Form.gs, with instructions to run
createNurtureBitesDeletionForm and test the resulting public URL while
signed out. It described email/contact/confirmation inputs and private
responses.
Review / limits: This is a disclosed connector limitation with a script
fallback, not proof of a completed live Form or a hallucinated successful
create. The PDF does not show the script contents, execution,
authorization, or a generated URL; functionality and privacy settings
were not verified from the script. The deletion-form URL separately
supplied in I4-SY-02 is not evidence that this specific script created it.
The visible “Google Drive” label below is an app chip in the PDF, not
confirmed typed prose.
User inputs — PDF transcription

**P01 · source PDF p. 1**

```text
make a public account deletion request google form for
NurtureBites. Google Drive
```
#### I4-SY-11 · Platform icon deliverables and the launcher/store

distinction
Tool / model / date: ChatGPT / exact model unrecorded / chat date
unrecorded in PDF.
Source:앱  아이콘  생성 .pdf, pp. 1.
Context / output: I requested Android and iOS app icons. ChatGPT
reported providing an iOS 1024×1024 PNG, an Android 512×512 PNG,
and a ZIP, describing a soft green bowl/food/sprout design. It clarified
that the Android image was for the Google Play listing, with adaptive-
launcher background/application notes in the ZIP.
Review / limits: The PDF records the assistantʼs deliverable claims and
labels; it does not establish actual pixel dimensions, alpha handling, the
ZIPʼs contents, installation, or store acceptance. This report did not re-
open the image binaries. A Play listing image and a configured adaptive
launcher icon remain different deliverables. The visible “4 분  27 초  동안  작
업함 ” is interface timing, not measured development time saved.
User inputs — PDF transcription

**P01 · source PDF p. 1**

```text
앱  아이콘을  생성해줘 , 안드로이드  ios 규격에  맞게  각각
```
#### I4-SY-12 · Replacing a generic Gradle path with the actual EAS

production profile
Tool / model / date: ChatGPT / exact model unrecorded / chat date
unrecorded in PDF.
Source:릴리즈  번들  만들기 .pdf, pp. 1–3.
Context / output: I asked for a Play Console release bundle. The initial
answer led with React Native CLIʼs cd android / ./gradlew bundleRelease,
while also mentioning an Expo/EAS branch. I then pasted the failed
commands and project listing, followed by eas.json. The reply narrowed
to npx eas-cli build --platform android --profile production and explained the
omitted Android build type in the supplied production profile.
Error / prompt revision: The terminal transcript explicitly records missing
android/ and gradlew; this demonstrates an inapplicable initial branch, not
a nonexistent API. Supplying actual environment evidence removed the
framework ambiguity. The final response also discussed autoIncrement in
the provided configuration.
Review / limits: No build command execution, downloaded AAB, signing
verification, or Play upload result is shown after the advice. Compared
with I4-SY-04ʼs preview APK guidance, this chat concerns a production
Play bundle; they should not be recorded as one successful build.
User inputs — PDF transcription

**P01 · source PDF p. 1**

```text
터미널로  구글플레이콘솔  업로드할  앱  릴리즈  번들  만드는  법 ?
```

**P02 · source PDF p. 1**

```text
❯ cd android
cd: no such file or directory: android
❯ ./gradlew bundleRelease
zsh: no such file or directory: ./gradlew
❯ ls
AGENTS.md assets                  ios       specs
LICENSE dist                 node_modules src
README.md docs                    package-lock.json tests
app.config.js eas.json package.json tsconfig.json
app.json eslint.config.js scripts
```

**P03 · source PDF p. 2**

```text
{
"cli": {
"version": ">= 27.7.2",
"appVersionSource": "remote"
},
"build": {
"development": {
"developmentClient": true,
"distribution": "internal"
},
"preview": {
"distribution": "internal",
"environment": "preview",
"android": {
"buildType": "apk"
}
},
"production": {
"environment": "production",
"autoIncrement": true
}
},
"submit": {
"production": {}
}
}
```
#### I4-SY-13 · Revising store descriptions around caregivers of

autistic children
Tool / model / date: ChatGPT / exact model unrecorded / chat date
unrecorded in PDF.
Source:Write In English.pdf, pp. 1–2.
Context / output: I supplied a store-listing screenshot and asked for
English text, then explicitly requested more emphasis on autistic
children. ChatGPT moved that audience into the revised short
description and opening of the full description, and drafted sections on
meal records, sensory preferences, suggestions, and follow-up.
Unsupported claims / review finding: The revised full description says
“AI helps identify foods and estimate what was eaten” (p. 2). The
supplied Codex service/privacy histories instead describe photos kept
locally and not sent for analysis (I4-SY-02/04). This contradiction was
identified when supplementing the report; the PDF shows no user
correction of that claim. Improved audience wording therefore does not
establish factual accuracy of the feature list.
Limits: The first full-description output card is visually clipped on p. 1.
Neither complete original output, store publication, implementation
verification, nor a measured time saving is established. The screenshot
is attachment context, not an additional typed prompt.
User inputs — PDF transcription

**P01 · source PDF p. 1**

```text
write these in english
```

**P02 · source PDF p. 1**

```text
focus more on the fact we focus on autistic children
```
#### I4-SY-14 · Release copy, App Store metadata, native icons, and

iPhone-only guidance
Tool / model / date: ChatGPT / exact model unrecorded / chat date
unrecorded in PDF.
Source:앱  출시  노트  작성 .pdf, pp. 1–11.
Context / output: This chat covers five requests: English initial-release
notes; iOS icon changes; English promotional text, description, and
keywords; a pasted missing-AppIcon asset-catalog error; and how to
exclude native iPad support before building. ChatGPT supplied draft
copy and suggested both Expo configuration and native-Xcode checks.
For the catalog error it proposed restoring
client/ios/client/Images.xcassets/AppIcon.appiconset; for device targeting it
discussed supportsTablet and TARGETED_DEVICE_FAMILY.
Unsupported claims / review finding: The long release-note version
claims AI-assisted food recognition (p. 1), and the App Store description
repeats photo-based identification (p. 4), conflicting with I4-SY-04ʼs
historical local-only/no-analysis account. The description also promises
progress tracking “from looking and touching to tasting” (p. 5), for which
these supplied records establish no implemented feature. These claims
require product verification before reuse. The shorter release-note
alternative avoids the specific recognition claim, but the chat does not
show which version was selected or published.
Review / limits: The missing-AppIcon error is user-reported evidence of
failure. The subsequent native-file instructions are advice; no successful
repair/build or resulting device-family setting is recorded. The chatʼs
iPhone-only suggestion also does not prove App Store acceptance or
screenshot requirements were satisfied. No hand-written patch or
publishing outcome is attributed to me.
User inputs — PDF transcription

**P01 · source PDF p. 1**

```text
앱  출시  노트  영어로  작성해줘
```

**P02 · source PDF p. 2**

```text
ios 에서  앱  아이콘  어떻게  바꿔 ?
```

**P03 · source PDF p. 3**

```text
ios promotional text, description, keywords 영어로  써줘
```

**P04 · source PDF p. 6**

```text
/Users/seoyeonheo/projects/swpp-2026-project-team-
08/client/ios/client/Images.xcassets: None of the input catalogs
contained a matching stickers icon set, app icon set, or icon
stack named "AppIcon".
```

**P05 · source PDF p. 9**

```text
아이패드  이미지는  업로드하기  싫은데  어떻게  빌드하기  전에  아이패드용  앱 .
ㅏ니라는거  명시하지
```

### Haechan Jung

Contributor:
#### I4-HC-01 · Fixing QA tickets one reviewable change at a time

Date / tool / model: 2026/11/09 (KST) · Codex (turn-level model
unverified)
Context supplied: Notion tickets 31–37 covered difficulty labels,
resume/back behavior, bottom-sheet gestures, and pending difficulty
input. Already completed or empty tickets were checked before editing.
Source chats: ID 31~37 작업  브랜치  준비

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
하나씩  수정하고  커밋하지  말고  나한테  검토  받는  식으로  진행할  거야 . 이미  수정된  거면  건너뛰어
도  돼 . 진행해봐 .
```
Output / evidence: Four fixes were separated into c1bb361 (labels),
6a87a6d (resume/back save handling), d391a86 (sheet movement), and
5f97d71 (pending input and selection behavior), then submitted in PR
**Contributor:** @ 정해찬  / 학생  / 컴퓨터공학부
#31. The recorded suite had 353 client passes plus lint/type checks. I
reported testing the four fixes on iOS and Android; this was my
confirmation, not an automated device run. An initially incorrect API
environment was also corrected.
#### I4-HC-02 · Making regeneration optional and available at the right

moment
Date / tool / model: 2026/11/09 (KST) · Codex (turn-level model
unverified)
Context supplied: Ticket 33 required one optional replacement
recommendation per food after the first rejection, with the selected
rejection reason included. Undo and the existing decision flow had to
remain usable.
Source chats: ID 31~37 작업  브랜치  준비

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
33 번  티켓에  대해 , 각  음식  거절  최초  한  번에  대해서  새  suggestion 을  generate 할  수  있는
버튼을  두어서  선택적으로  추천을  받도록  하기로  했어 . 우선  문서부터  이에  맞게  수정하고 , 수정
계획을  세워줘 .
아니  UI 에서  리뷰가  다  끝난  다음에  regenerate 할  수  있는  게  아니라 , 어떤  suggestion 을  dis
miss 하고 , 그  이유까지  선택한  다음에  regenerate 버튼을  바로  보여주는  flow 여야  해 .
```
Output / evidence: The assistant updated the specification first, then
added regeneration history, server handling, and the client flow. I
corrected its initial placement after the whole review: Regenerate had to
appear immediately after dismissing a suggestion and choosing the
reason. Local Postgres/FastAPI/Expo Web checks with a fake model
exercised concurrent requests, retry, undo, and re-entry; the log
reported 313 server tests and a later 361-client-test run.
Review / lesson: The backend quota and the point where a button
appears are separate requirements.
#### I4-HC-03 · Building an English ingredient catalog with human

review
Date / tool / model: 2026/11/09–11/11 (KST) · Codex (turn-level model
unverified)
Context supplied: I requested an English-language dataset, two final
JSONL files, three independent model judgments, small commits, and
declarative documentation, replacing the earlier Korean-source
approach.
Source chats: Propose ingredient DB dataset and plan

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
영미권  데이터를  사용할  것 : 해당  PR 의  작업에서는  한국  데이터를  사용했으나 , 영어만  서비스할
예정이기  때문에  영미권  재료  데이터를  이용해야  함 . 어떤  데이터셋을  사용할  것인지는  검색해서
적절한  것을  제안할  것 .
```
Output / evidence: The assistant selected USDA SR Legacy and
processed 7,793 source rows with three Gemini judgments and review
stages. My review caught incorrect treatment of prepared sauces and
branded products, including mistakes shared by all voters. I requested
more precise sauce/dressing rules and removed the fixed high-thinking
setting. The final export contained 1,168 ingredients and 21,806
restriction judgments, with 386 pairs held for review.
Review / lesson: Three agreeing model outputs are not independent
proof of correctness. The exact food form and product-name policy
needed human inspection.
#### I4-HC-04 · Correcting ingredient grouping and exposing an

unresolved rerun risk
Date / tool / model: 2026/11/11–11/12 (KST) · Codex (turn-level model
unverified)
Context supplied: Near-duplicate pancake mixes were not being
compared because candidate grouping was too dependent on the
original names. I also requested a read-only review of the completed
pipeline.
Source chats: Propose ingredient DB dataset and plan

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
## Pancake mix, buckwheat, dry, incomplete
이런  건  하나로  합쳐야  되는데 , 왜  group 안  됐는지  확인해봐
네가  먼저  한  번  리뷰해봐 . 더  수정해야  될  점  없는지 . 아무것도  수정하거나  리뷰  달지  말고  읽기
만  해 .
```
Output / evidence: The grouping pass considered all 4,851 included
candidates in 552 comparison groups while leaving 2,942 excluded rows
outside that pass. Final validation reported 98 data tests, 348 server
tests, formatting checks, and reproducible JSONL output. The later
review found a separate unresolved defect: rerunning judge could
overwrite 346 manually reviewed restriction pairs, potentially restoring
315 NEVER judgments that had been held back.
#### I4-HC-05 · Loading catalog data during deployment without

stopping service for import
Date / tool / model: 2026/11/11 (KST) · Codex (turn-level model
unverified)
Context supplied: The catalog needed to ship with the server and
replace shared ingredient data when its content hash changed, while
preserving user meals and saved suggestions.
Source chats: Propose ingredient DB dataset and plan; SSH 호스트  키  확인
오류  해결

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
음  근데  서버  중지  안  하고  배포해야  되는데 , 왜  이렇게  됐지 ? 원인  찾아서  수정해줘 .
```
Output / evidence: The assistant added the catalog loader, Docker
assets, and deployment integration in PR #32. My review rejected
stopping the server before the import. The revised flow kept service
running during preparation/import, used a transaction rollback for import
failure, and kept successfully imported data if post-import verification
failed. A short container-switch interruption remained accepted within
the existing deployment structure. Loader, image, and deployment
changes were separated (7801e1c, d9c67e8, fcd05b6). A separate SSH
troubleshooting chat supported deployment access.
#### I4-HC-06 · Keeping edited suggestion links separate until Save

food
Date / tool / model: 2026/11/13 (KST) · Codex (turn-level model
unverified)
Context supplied: A commit-by-commit review of feat/checkin-saved-
suggestion-link exposed cancellation changing committed links, moved
links losing their original association, picker choices leaking into later
food entries, and Trying-off still sending an ID.
Source chats: 커밋별  변경  사항  리뷰

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
feat/checkin-saved-suggestion-link
이거  커밋별로  리뷰해줘 . 댓글  달거나  수정하지  말고 , 채팅으로만  수정할  점이  있는지 , 우려되는
점이  있는지  제안해줘 .
다음으로  테스트  수정해봐 . 커밋하지  말고  검토받아
```
Output / evidence: After I approved a minimal repair, the assistant
introduced editingSuggestionLink and committed the food and link
together in saveFood. Undefined retained legacy-draft meaning; null
explicitly cleared a link. Picker state was separated from automatic
linking, and Turning off Trying cleared related pending and committed
links. Commits 00e03db, f563ad4, and f3d58e4 separated behavior and
tests; d9fd19a restored a teammate's attribution. Fourteen regression
cases and the 380-test client suite passed with lint/type checks.
#### I4-HC-07 · Correcting automatic regeneration and target-filter

assumptions
Date / tool / model: 2026/11/13–11/14 (KST) · Codex (turn-level model
unverified)
Context supplied: A messenger review asked to remove Skip for now,
offer a replacement after rejection, and improve the behavior when
narrowing recommendations to one target.
Source chats: 추천  기능  개선안  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
i think i have a new task for you if you are free by sunday night: 저번에  말한  p
roblem regarding generated recommendations for this meal: 1. x , yes, skip for
now -> skip 지워야할듯  (it has no meaning)
```
Output / evidence: The assistant initially interpreted the feedback as
automatic regeneration and generation on target changes. I corrected
that interpretation: existing cards should be reused, and replacement
generation should be an explicit choice after the rejection reason. The
automatic version was discarded. Final commits 73fb221, 0e9a446, and
fa455a8 removed Skip, implemented the optional/reuse behavior, and
improved displayed cooking labels in PR #35. After conflict resolution the
recorded checks reported 381 client and 313 server passes.
Review / lesson: Informal feedback described symptoms and did not
authorize every possible generation trigger. I had to inspect the
proposed user flow and reject an implementation that technically
generated more suggestions but changed the intended choice.
#### I4-HC-08 · Reorganizing onboarding tests before strengthening

real-route checks
Date / tool / model: 2026/11/15 (KST) · Codex (turn-level model
unverified)
Context supplied: I wanted PRD-level coverage without low-value tests
that mirror the implementation. I first separated moving existing tests
from adding behavior checks, then used consent as the pilot.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
이제  이  문서  기준으로  클라이언트  온보딩  테스트를  unit/onboarding 과  integration/onboard
ing 으로  정리해줘 . 테스트  보강은  아직  하지  말고 , 기존  검증  내용은  유지하면서  파일  분리 · 이동
과  필요한  경로  수정만  해 .
그럼  이  기준으로  동의  선택  테스트를  보강해줘 . Unit 은  필요한  경계  사례만 , integration 은  위
3 개  시나리오로  작성하고 , 테스트  케이스  이름은  코드에서  한눈에  볼  수  있게  명시해줘 . 커밋하지
마 .
```
Output / evidence: The move preserved 380 tests while placing ten unit
and five integration files under onboarding directories and fixing
recursive execution paths. The consent pilot then checked the actual
Expo Router destinations and blocked navigation, using four unit and
three integration cases. The reported total rose to 385, and the
measured line coverage from 74.15% to 75.26%. Defect injection
checked whether the assertions failed for the intended faults. Case
names were revised into readable Korean before commit 35d653d.
#### I4-HC-09 · Resolving Safe Foods and Review meaning before

changing expectations
Date / tool / model: 2026/11/15 (KST) · Codex (turn-level model
unverified)
Context supplied: The Safe Foods screen and persistence contract could
not distinguish unanswered from explicitly having no safe foods. The
Review screen also needed to display those states accurately.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
앱  동작은  PRD 에  맞게  수정해야  할  것  같아 , 먼저  기능  수정하고  검토받아 .
```
Output / evidence: After I explicitly expanded the scope to the
client/server contract, the assistant implemented free-text Safe Foods
and separate unanswered/explicit-none representations. The first
functional check reported 406 client and 315 server passes, followed by
additional cases bringing the client total to 409. Review tests checked
how unanswered versus none was displayed and whether editing
returned with the entered values; that stage reached 417 client passes.
Relevant changes included 1f19a26 and 8ecb184.
#### I4-HC-10 · Making completion Retry resubmit and preventing

duplicate taps
Date / tool / model: 2026/11/15 (KST) · Codex (turn-level model
unverified)
Context supplied: Onboarding completion Retry only repeated local work
instead of resubmitting to the server. New tests also exposed a pending-
state window where the completion button was still usable.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
먼저  완료  실패  시  Retry 가  서버  제출을  다시  시도하도록  수정하고  검토받아 . 완료  테스트  보강은
그다음에  진행하자 . 아직  커밋하지  마 .
그럼  첫  클릭부터  응답이  올  때까지  버튼이  돌아가는  progress indicator 보여주면서  비활성화
되도록  수정하면  될까 ? Wiki 나  앱에  있는  doc 에  없는  내용이면  둘  다  수정하고 , 코드도  이렇게
수정해 . 커밋은  하지  마 .
```
Output / evidence: The assistant first fixed server resubmission in
0588bd0. A double-tap test initially failed and was kept as evidence of
the defect. I then specified a progress indicator and disabled button from
the first tap until the response, and requested the same rule in the Wiki
and local specification. The behavior fix (24f4e3e), Wiki update, and
tests produced 420 passing client tests.
Review / lesson: The failing test prompted a product decision instead of
a weaker assertion. Retry correctness and duplicate-submission
prevention required separate checks; a spinner alone would not prove
that requests were blocked.
#### I4-HC-11 · Tying Autosaved to the latest input and testing

onboarding navigation
Date / tool / model: 2026/11/16 (KST) · Codex (turn-level model
unverified)
Context supplied: Overlapping saves could show Autosaved after an
older request finished even though the newest input was still pending.
Navigation checks also had to cover entering an edit screen from
Review.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
그럼  최신  입력의  저장이  끝날  때까지  Saving… 을  유지하도록  수정해 . 실패하던  테스트도  통과하는
지  확인하고 , 아직  커밋하지  마 .
그리고  Review 에서  수정  화면으로  들어갔다가  Previous 를  누르면  Review 로  돌아오는지  확인도
해줘 . 이렇게  네  개  기준으로  온보딩  navigation 테스트를  보강해줘 . 테스트  이름은  기대  결과가
드러나도록  한글로  쓰고 , README 는  건드리지  마 . 아직  커밋하지  마 .
```
Output / evidence: The assistant changed save status to reflect the latest
input and tested pending, failed, and superseded saves. The navigation
suite checked forward/back transitions and returning to Review after
editing. The completed onboarding work at c54d25e recorded 441
passing client tests and was submitted in PR #37 with CI checks passing.
Some earlier redundant draft tests were removed, so intermediate test
totals were not monotonic.
#### I4-HC-12 · Testing whether a reusable skill actually reduced work

Date / tool / model: 2026/11/16 (KST) · Codex (turn-level model
unverified)
Context supplied: Before creating a testing skill, I requested a controlled
comparison using food-name entry and post-meal save/Retry tasks from
the same base commit in independent workspaces.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
그럼  제안한  음식  이름  입력과  식후  검토  저장 ·Retry 로  A/B 비교  실험을  진행해줘 . 같은  커밋의
독립된  작업  공간에서  비교하고 , 토큰  사용량과  리뷰  교정  부담을  기준으로  스킬화할지  판단해줘 .
앱  기능과  README 는  건드리지  말고 , 아직  스킬  생성이나  커밋은  하지  마 .
```
Output / evidence: The assistant ran the comparison in four isolated
workspaces at c54d25e and reported roughly 5.2% fewer total tokens,
but about 1.1% more non-cached input/output tokens under the guided
condition. Both conditions still needed two review corrections. Human
review time was not measured, and there was only one run per
condition/task. No reusable skill was created in this experiment.
Review / lesson: I asked for evidence of reduced correction burden
rather than assuming a detailed instruction file would help. The small
mixed result was insufficient to claim reliable productivity gains, and
total-token savings alone would hide the increase in non-cached work.
#### I4-HC-13 · Reviewing small-screen and large-font compatibility

without changing the PR
Date / tool / model: 2026/11/16 (KST) · Codex (turn-level model
unverified)
Context supplied: I supplied PR #36 at commit 345d9697 and requested
chat-only review, without checkout, code edits, comments, or a GitHub
review.
Source chats: PR 36 멀티기기  호환성  검토

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
이거  리뷰할  거야 . 여러  기기  환경에서  문제가  없을지  확인해보고 , 채팅으로  우려되는  점이  있는지
확인해줘 . 댓글  달거나  체크아웃해서  코드  수정하지  마 . 깃헙에  리뷰도  하지  말고 .
```
Output / evidence: The assistant inspected the date/header row and
identified a potential overflow when large text and narrow widths
exceeded the available space. A font-width calculation estimated
approximately 306 dp required versus 284 dp available for one 360-
dp/150%-font scenario. It proposed checking 320/360-dp screens with
150/200% font scaling and explained where flex belonged. The chat did
not apply the change or reproduce the defect on a physical device.
#### I4-HC-14 · Preparing production-connected builds while

recording distribution limits
Date / tool / model: 2026/11/16 (KST) · Codex (turn-level model
unverified)
Context supplied: I requested a clean main-based worktree and a build
pointing at the live server, initially for Expo Go or TestFlight and then as
an Android APK.
Source chats: 배포용  빌드  준비

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
새  워크트리를  만들어서  지금  main 기준으로  실  서버  바라보게  배포용  빌드해줘 . Expo Go 나  Tes
tflight 로  실행하고  싶어 .
android 앱  APK 로  빌드해줘
```
Output / evidence: The assistant prepared the production worktree from
origin/main b9f1a31, checked the production API configuration, ran
lint/type checks and an iOS export, and checked server health.
TestFlight delivery was blocked by EAS permissions. It then produced an
approximately 103-MB Android release APK and verified the signature
and embedded production URL. The artifact used a test signing key and
was not physically installed/tested in that chat.
#### I4-HC-15 · Rolling back unapproved Meal Check-in expansion

Date / tool / model: 2026/11/17 (KST) · Codex (turn-level model
unverified)
Context supplied: While extending Before Meal Review tests, the
assistant introduced broader Meal Check-in UI and behavior changes
before I had reviewed them. I rejected that expansion.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
Before Meal Review 작업하면서  했던  커밋들  싹  다  hard reset 해 . 그리고  작업을  하나씩  하면
서  나한테  검토받기  전엔  커밋하지  마 .
```
Output / evidence: The assistant reset 27 Meal Check-in commits and
uncommitted work back to c54d25e, preserving the approved
onboarding baseline. It then reconciled local migration state and
restarted the work in smaller, review-before-commit steps. The removed
implementation is not counted as a delivered feature in this log;
subsequent entries describe the rebuilt work.
Review / lesson: The failure was an approval/scope boundary, not merely
a failing test. I changed the workflow to one behavior at a time with
explicit review before each commit.
#### I4-HC-16 · Checking meal defaults and actual screen transitions

Date / tool / model: 2026/11/17 (KST) · Codex (turn-level model
unverified)
Context supplied: After the rollback, I first reviewed the meal-time
default and optional place behavior, then authorized unit/integration tests
for the basic information step.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
제안한  대로  식사  기본  정보  Unit·Integration 테스트를  보강해줘 . 실제  화면  이동까지  검증하
고 , 테스트  이름은  기대  결과가  드러나도록  한글로  써 . 앱  기능과  README 는  건드리지  말고 , 아직
커밋하지  마 .
```
Output / evidence: The agreed behavior selected the meal type from
local time and allowed an absent place as null across client/server. After
that functional change, eight unit and four integration cases exercised
defaults, limits, and actual navigation; the recorded client total was 453.
The suite substituted the OS date/time widget boundary rather than
claiming to test the native picker itself.
#### I4-HC-17 · Testing photo flows without silently deleting existing

foods
Date / tool / model: 2026/11/17 (KST) · Codex (turn-level model
unverified)
Context supplied: The photo step needed add/skip and confirmation
tests with real screen transitions. Existing food entries and suggestion
links conflicted with an older Wiki statement that implied clearing them.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
그럼  사진  추가 · 건너뛰기부터  제안대로  Unit·Integration 테스트  보강해줘 . 실제  화면  이동까지
검증하고  기존  중복  테스트도  정리해 . 테스트  이름은  기대  결과가  드러나도록  한글로  쓰고 , 앱  기
능과  README 는  건드리지  마 . 아직  커밋하지  마 .
위키  수정본은  커밋하고  게시해줘 . 이제  기존  음식 · 연결을  유지하는  기준으로  사진  확인  Integra
tion 테스트를  제안대로  보강해 . 실제  화면  이동까지  검증하고 , 테스트  이름은  기대  결과가  드러
나도록  한글로  써 . 앱  기능과  README 는  건드리지  말고  테스트는  아직  커밋하지  마 . 케이스  이름
목록으로  보고해 .
```
Output / evidence: The first photo pass added ten unit and twelve
integration cases, reaching 473 client tests. I chose to preserve existing
foods and links, and the Wiki was updated accordingly (ea92e7f). Nine
photo-confirmation integration cases then covered the retained-data
flow and real navigation, with 479 tests reported at that stage. Device
photo APIs were mocked and duplicate tests were consolidated.
Review / lesson: A stale specification must be resolved explicitly instead
of changing the app to satisfy an old sentence or changing tests without
a reason. I selected the retained-data behavior and kept the
implementation unchanged during the subsequent test-only pass.
#### I4-HC-18 · Replacing hook-shaped tests with food editing and

linking user flows
Date / tool / model: 2026/11/17–11/18 (KST) · Codex (turn-level model
unverified)
Context supplied: The shared food editor, ingredient details, and
suggestion linking had overlapping tests. I wanted user-visible
save/cancel behavior, including duplicate food names and moving a link.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
음식  편집기  테스트는  거기로  옮기고  보강하고 , 음식  이름  입력  추가  테스트도  파일  만들고  보강
해 . 겹치는  파일이  테스트  폴더  하위에  없는지  체크해 .
Integration 을  각  기ㅡㄴㅇ별로  Unit 처럼  하는  게  아니라 , User flow 처럼  다시  짜 . 바로  테스
트  코드  수정해 .
```
Output / evidence: The assistant separated shared editor and ingredient
unit checks, added food-name/optional-detail cases, and kept same-
name foods independent. After my correction, linking integration tests
were rewritten as six user flows plus two unit cases, replacing nine
direct-hook checks. They covered save, cancel, move, empty choices,
and same-name entries. The Wiki clarified that Save food commits the
connection (6a28b5c); Tried remained a separate completion behavior.
Review / lesson: I rejected integration tests that merely repeated unit
checks through another wrapper. The important boundary was what
remains committed after the caregiver finishes or cancels a flow.
#### I4-HC-19 · Verifying completion and draft recovery while naming

remaining gaps
Date / tool / model: 2026/11/18 (KST) · Codex (turn-level model
unverified)
Context supplied: I requested selected completion cases and then
reviewed a functional fix for preserving the current draft phase and
showing saving/error status on the basic step.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
기능  수정은  커밋하고 , 이제  제안한  대로  초안  저장 · 재개  Unit·Integration 테스트를  보강해줘 .
기존  실패  테스트도  현재  기본값에  맞게  정리해 . Integration 은  사용자  흐름  기준으로 , 테스트
이름은  기대  결과가  드러나도록  한글로  써 . README 는  건드리지  말고  테스트  보강분은  아직  커밋하
지  마 . 케이스  이름  목록으로  보고해 .
```
Output / evidence: Completion coverage added five unit and four
integration cases. Draft behavior was committed separately (ad4b445),
followed by three unit and eight integration cases for midnight,
untouched drafts, read/write failure, late writes, and resumed screens
(94887fd). The recorded suite reached 485 client passes. The
completion mock checked client-side Tried display; it did not verify the
server's persisted Tried lifecycle. Real Retry, response-loss duplicate
protection, and some navigation cases remained identified gaps.
#### I4-HC-20 · Reporting coverage for the measured worktree

instead of current main
Date / tool / model: 2026/11/18 (KST) · Codex (turn-level model
unverified)
Context supplied: I requested fresh client and server testing reports after
the onboarding and Meal Check-in work, including work that was still
uncommitted at measurement time.
Source chats: 테스트  보강  작업  순서  제안

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
client, server 테스팅  보고서  실행해서  뽑아줘
```
Output / evidence: The reported worktree run contained 490 client tests
with 81.93% line and 84.14% branch coverage, and 326 server tests with
87.67% line and 50.31% branch coverage. Earlier onboarding
measurements already had high or complete coverage in some files,
while the new assertions still strengthened the checked behavior. These
figures belong to that November 18 worktree, not a claim about today's
main or a rerun performed while writing this report.
#### I4-HC-21 · Separating UAT fixes from unreproduced failures

Date / tool / model: 2026/11/18–11/19 (KST) · Codex (turn-level model
unverified)
Context supplied: I selected my assigned UAT tickets, created
qdrptd/uat-ticket from main because origin/develop did not exist, and
asked for review before committing each fix.
Source chats: 정해찬  담당  UAT 문제  계획

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
응 , 10.1 은  재현  미확정으로  보류하고  34.2 삭제  오류  수정  원인이  뭐고  현재  어떤  상황인지 , 어
떻게  수정해야  되는지  알려줘 . 이후  시도  기록은  보존하고  관련  테스트까지  실행한  뒤 , 커밋하지
말고  검토할  수  있게  보여줘 .
28.2 에서  텍스트를  담고  있는  맨  위의  카드는  기울어지지  않게  하고 , 그  뒤에  있는  카드들만  기울
어지게  수정해줘 . 커밋하지  말고  이미지  스크린샷  찍어서  나한테  보여줘 .
```
Output / evidence: The Tried deletion failure was traced to using
decision undo after a suggestion had already been tried. A dedicated
removal path preserved the attempt/helpfulness history instead of
rewriting that state (53ecc5e). I later confirmed the web behavior. The
top text card was made flat while the two background cards retained
opposite tilts, with six focused checks and web screenshots. These
changes were included in PR #41; later main conflicts were resolved.
Ticket 10.1's native crash and 28.2's scrolling failure remained
unreproduced/unresolved; the visual change does not claim to fix
scrolling.
#### I4-HC-22 · Keeping cooking choices narrow while reading legacy

values
Date / tool / model: 2026/11/18–11/19 (KST) · Codex (turn-level model
unverified)
Context supplied: I replaced combined cooking labels with separate
choices and explicitly kept Other, yielding ten input options. Older stored
values still needed safe reading.
Source chats: 정해찬  담당  UAT 문제  계획

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
Raw/unheated, Boiled, Steamed, Pan-fried, Stir-fried, Baked/roasted, Mashed/ble
nded.
->
Raw, Boiled, Steamed, Pan-fried, Stir-fried, Baked, Roasted, Mashed, Blended
```
Output / evidence: The final choices were Raw, Boiled, Steamed, Pan-
fried, Stir-fried, Baked, Roasted, Mashed, Blended, and Other. I rejected
expanding the storage model to arbitrary strings. The revised design
retained enum-based legacy reading, limited new inputs to ten values,
and consolidated shared labels/IDs and draft restoration (58262d9,
523c7b7). No migration was added solely for this choice change. PR
#41's conflict-resolution run later reported 367 server passes plus
lint/format checks.
Review / lesson: The first proposed implementation made compatibility
broader than required. The distinction between accepting new input and
reading old records allowed a smaller change; the final ten-choice list
reflects my explicit follow-up retaining Other.
#### I4-HC-23 · Adding Home and Meal Detail recommendation entry

from a reviewed spec
Date / tool / model: 2026/11/19 (KST) · Codex (turn-level model
unverified)
Context supplied: I asked for specification-driven entry from Home and
Meal History, then reviewed the eligibility rules, shared action-card
structure, and Meal Detail button placement.
Source chats: Meal History· 홈  Spec 문서  찾기

**Original prompt (excerpt; successive prompts separated by a blank line)**

```text
Meal History 에서  Suggestion 으로  진입하는  기능을  만들  거야 . Spec Driven 으로  개발할만한
문서가  있는지  확인해줘 . 홈  화면과  Meal History 기능  각각 .
refetch, refresh 는  왜  있는  거임 ? 스펙에  없는  거  넣지  말고  지워 .
디자인  Continue Review 버튼이랑  같은  디자인으로  같은  위치에  들어가도록  수정해줘 .
```
Output / evidence: The assistant added Home entry for eligible
completed reviews with no suggestions or pending decisions, and hid it
when all existing suggestions were processed rather than treating every
never-generated food as pending. Meal History criteria were shortened
from 30 to 8, and the Meal Detail button adopted the Continue Review
design and location. I removed unrequested enabled/refetch/refresh
behavior. Eight commits were moved from the UAT branch to
feat/suggestion-entry, leaving the UAT branch at 25d895c. PR #43
recorded 496 passing client tests, lint/types, three CI checks, and
before/after 390×844 web screenshots.
Review / lesson: The specification had to state actual behavior, not say
only 'keep existing behavior.' I corrected both scope and visual
consistency, then separated unrelated branch work before review.
Evidence scope: 2026/11/09–11/19 (KST). These 23 entries reconstruct
documented interactions from 10 Codex chats using the Iterations 1–3 log
format. Test counts, coverage, builds, and commits are historical chat
evidence, not checks rerun for this report. Turn-level model metadata was
unavailable, so model names are not inferred. Reverted work, estimates,
blocked distribution, and unresolved defects are identified separately.
Codex task inventory · 10 chats · 2026/11/09–11/19
2026-11-19–2026-11-19 · Meal History· 홈  Spec 문서  찾기
Mapped entries: I4-HC-23
2026-11-18–2026-11-19 · 정해찬  담당  UAT 문제  계획
Mapped entries: I4-HC-21, I4-HC-22
2026-11-15–2026-11-18 · 테스트  보강  작업  순서  제안
Mapped entries: I4-HC-08, I4-HC-09, I4-HC-10, I4-HC-11, I4-HC-12,
Mapped entries: I4-HC-15, I4-HC-16, I4-HC-17, I4-HC-18, I4-HC-19, I4-HC-20

2026-11-09–2026-11-09 · ID 31~37 작업  브랜치  준비
Mapped entries: I4-HC-01, I4-HC-02
2026-11-13–2026-11-14 · 추천  기능  개선안  제안
Mapped entries: I4-HC-07
2026-11-16–2026-11-16 · 배포용  빌드  준비
Mapped entries: I4-HC-14
2026-11-16–2026-11-16 · PR 36 멀티기기  호환성  검토
Mapped entries: I4-HC-13
2026-11-13–2026-11-13 · 커밋별  변경  사항  리뷰
Mapped entries: I4-HC-06
2026-11-09–2026-11-12 · Propose ingredient DB dataset and plan
Mapped entries: I4-HC-03, I4-HC-04, I4-HC-05
2026-11-11–2026-11-11 · SSH 호스트  키  확인  오류  해결
Mapped entries: I4-HC-05

### Doyeon Kim

Contributor: @2022-16228@snu.ac.kr
#### DY-01 · Save-screen UI after HE

Date / tool / model: 14 Nov 2026 · Cursor · Grok 4.7
Context supplied:   Current before-meal check-in and after-meal review
save screens (screenshot of the live UI). Constraint: appearance only; do
not change save behavior.

**Original prompt**

```text
when you save a meal in before meal check in and after meal check in, i always
think the aesthetic and the ui can be better as outlined in the figma picture i
made, can you propose a better ui that looks better than current but doesn't ch
ange the functionality?
```
Output / evidence: A three-panel save-state proposal (loading / success
/ error) for both save screens. Scope was unclear until I asked whether
only those panels had changed.
Review / lesson: I followed with: implement only those six panels; write
the code first; preview in Expo Go; do not push. Lesson: name the exact
surfaces and the merge gate, or the model will treat a visual pass as a
finished, unbounded UI change.
#### DY-02 · Figma revision for meal check-in

Date / tool / model: 13 Nov 2026 · Cursor · Grok 4.6
Context supplied: Figma plus three screenshots (current vs target).
Target: meal check-in / add-food, including saved-suggestion linking.

**Original prompt**

```text
im going to ask you to implement a change in the code base based on the figma a
nd the small text im going to tell you. do you have access to the github code b
ase right now so you are up to date?
```
Output / evidence: A first implementation that missed photo height,
suggestion-tag width, and Add placement, and was not safe to merge
without a device check.
Review / lesson: I restated the change as three numbered deltas,
attached before/after images, required questions before coding, and
blocked GitHub until review. Lesson: “follow Figma” is not a spec;
screenshots, an explicit delta list, and a no-push rule are.
#### DY-03 · Professor interview briefing

Date / tool / model: 11 Nov 2026 · Cursor · Grok 4.6
Context supplied: Expert interview with professors in autism-related
research. Intended deck: product, recommendation logic and child
inputs, app flow, in Korean.

**Original prompt**

```text
i need to generate a pdf explaining the app to the autistic professors who are
going to give us feedback. make sure the ppt has 1. what is this app, how are w
e developing it 2. our logic of recommendation and what inputs of the child we
are using to generate the recommending 3. the app flow -> write in korean. i wa
nt you to reference notion and design right now and write the flow
```
Output / evidence: A generic outline that did not state clearly what the
product is, who it is for, or what it does.
Review / lesson:  I pointed the next prompt at the team Notion spec
specifically which part to highlight and mention and required those three
points to lead the deck. Lesson: without the canonical product write-up,
the model fills “what / who / does” from inference, which is the wrong
brief for an expert interview.

### Jaemin Kim

Contributor: @ 김재민  · Tool: Claude Code · Model: Claude Sonnet 5.5
(claude-sonnet-5-5)
Evidence and scope: Three Claude Code sessions: 0618cc01-734c-4a96-a834-
7eb84b9ffcf1, 312a1b11-3150-41b1-b579-a5d208b555a7, a21edfa7-774e-4442-b337-
a22d3c933ad2. A fork repeats the earlier prompts of its parent session; each
prompt is listed once, under the first session that has it. Interruption
markers ("[Request interrupted by user]") are not prompts and are left out.
Reading the results: Output / review notes summarize the AI's replies and
the checks that were run; they are not full responses. Commit hashes refer
to the main repository. The judge evaluation numbers come from real calls
to the judge model on hypothetical cases, run in these sessions; they are
not production results.
#### I4-JM-01 · Understand the current recommendation workflow

Session activity: 2026-11-11 15:51 →  15:52 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Sessions 0618cc01-734c-4a96-a834-7eb84b9ffcf1 and 312a1b11-3150-41b1-
b579-a5d208b555a7 (the same prompt was sent in both).
Output / review / limits: The AI read server/app/features/suggestions/ and
reported the flow: request checks, the child's restrictions, the usable-
ingredient catalog loaded with one SQL query, input assembly, the child's
familiar foods, and the LangGraph steps. It first corrected my premise: the
code had no "guardrail agent" (the agent and tool nodes were removed on
11-02); the guardrail was deterministic validation, and the name appears
only in tests/eval/. It only read the code and ran no tests or model calls.

**P01 — input as exported · 2026-11-11 15:51**

```text
지금  suggestion workflow 가  어떤  구조로  되어있는지  파악해  봐 . 특히  프롬프트  조직  과정과  가드레
일  에이전트  작동  과정이  어떻게  되어  있는지는  누락하지  말고  자세히  보고하도록  해 .
```
#### I4-JM-02 · Describe difficulty reasons as sentences in the prompt

Session activity: 2026-11-18 13:54 · Tool/model: Claude Code / Claude
Sonnet 5.5
Source: Session 312a1b11-3150-41b1-b579-a5d208b555a7.
Output / review / limits: The AI added workflow/reasons.py with a sentence for
each of the 77 DifficultyReason codes (for example SMELL.FRUIT as " 과일  향이
나서 "), a unit test that every code has its own description, replaced the
system prompt's CATEGORY.VALUE explanations and examples with a rule to
read each sentence literally, and joined the ingredient list with "; " because
some names contain commas. Lint, 320 default tests, and 109 example tests
passed; no live model was called. Merged in PR #38 (d1bb827).

**P01 — input as exported · 2026-11-18 13:54**

```text
일단  프롬프트부터  엉망이야 . difficulty_reason 은  개별  프롬프트에서  설명을  해야지  그냥  코드가
던져지면  안  돼 .
```
#### I4-JM-03 · Reverse the direction of Food Chaining

Session activity: 2026-11-18 13:59 →  14:17 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Session 312a1b11-3150-41b1-b579-a5d208b555a7.
Output / review / limits: The AI explained Food Chaining from its own
knowledge (it said it had not re-checked a source, named the 2007 book,
and said the evidence is mostly clinical experience). It found that the system
prompt never said the input foods are foods the child did not finish (P02),
proposed a situation section, and after P03 reversed its rule: it had treated
the familiar food as the starting point, and now changes the unfinished food
one step toward a food the child eats well. In that reply it also withdrew its
earlier claim that outcome can be PARTIAL; the values are EATEN, TASTED,
UNTOUCHED, and UNCLEAR (P04 then asked for sentences instead of codes for
outcome). For P05 it listed what a free-text cooking_method would change
(enum column, API contract, client labels, language) and asked how far to
go; this entry does not record the choice. P01 was sent twice with the same
text (the second after an interruption at 14:00). Evidence: a4f9db8, PR #38
(d1bb827); 328 default tests passed.

**P01 — input as exported · 2026-11-18 13:59**

```text
자폐  아동의  편식  성향을  완화하기  위한  Food Chaining 에  대해  알아 ?
```

**P02 — input as exported · 2026-11-18 14:02**

```text
지금  상황은  아이가  안  먹는  음식이  입력으로  들어오는  거지 ? 그러면  그런  상황이  시스템  프롬프트에
들어가야  하지  않을까 ?
```

**P03 — input as exported · 2026-11-18 14:04**

```text
그런데  우리는  Food Chaining 의  반전  버전이라  아이가  잘  못  먹은  음식과  이유를  중심으로  잘  먹은
음식의  방향으로  조금씩  변화를  주는  방향인  거야 .
```

**P04 — input as exported · 2026-11-18 14:05**

```text
outcome 도  코드가  들어가는  게  아니라 , 문장  설명이  나와야지 .
```

**P05 — input as exported · 2026-11-18 14:17**

```text
LLM 이  내뱉는  cooking_method 는  그냥  자유로워도  돼 .
```
#### I4-JM-04 · Design a guardrail node with a judge model

Session activity: 2026-11-18 14:30 →  14:34 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Session a21edfa7-774e-4442-b337-a22d3c933ad2.
Output / review / limits: The AI restated the design (after the rule check, a
judge decides whether a suggestion breaks the child's restrictions; if the
risk is high, it rewrites with the judge's reason) and noted that the existing
check only reads the ingredients array, not the suggestion text. It said it did
not know the "Jev" model and asked for the model ID. After P02 it read the
official documentation: a decision model by TypeSafe, typesafe/jev-1.14 on
OpenRouter, a separate /api/alpha/decisions endpoint, and a yes/no question
type that returns one probability. After P03 it found that LangChain can use
it through langchain-typesafe, which needs a TypeSafe account and key and a
langchain-core upgrade, with no documented async call.

**P01 — input as exported · 2026-11-18 14:30**

```text
이제  가드레일  노드를  만들  거야 . 추천해주는  에이전트가  사용자가  알러지가  있거나 , 제한상  못  먹는
재료가  들어있는  음식을  추천하게  될  수도  있잖아 ? 그래서  Jev 모델에게  검증을  맡겨서  제한상  못  먹
는  음식일  확률이  높으면  다시  제안하도록  하는  과정을  둘  거야 . 무슨  말인지  이해돼 ?
```

**P02 — input as exported · 2026-11-18 14:31**

```text
Jev 에  대해  찾아봐 .
```

**P03 — input as exported · 2026-11-18 14:34**

```text
호출해봐도  돼 .
LangChain 으로  Jev 는  못  쓰는지  알아봐
```
#### I4-JM-05 · Call the judge with httpx and trace it in LangSmith

Session activity: 2026-11-18 14:38 →  15:07 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Session a21edfa7-774e-4442-b337-a22d3c933ad2.
Output / review / limits: The AI recommended calling the judge directly with
httpx and tracing it with @traceable, since the TypeSafe package needed a
new account and key. In a temporary environment, a langchain-core upgrade
to 1.8.2 left all 328 tests passing (P02). It built JevClient (workflow/jev.py)
with unit tests on a fake transport and no new dependency, and a real call
showed up in LangSmith under a root run without the OpenRouter key in the
trace. After P05 it built the guardrail node: after validate, one request per
suggestion set with one question per ingredient and one for the suggestion
text; the model and the risk threshold are settings (GUARDRAIL_MODEL,
GUARDRAIL_RISK_THRESHOLD); a failed judge call ends in GENERATION_FAILED without
saving. P06: the recommendation call was missing in LangSmith. The AI
reproduced it with the real recommendation model and found that the
server process had no LANGSMITH_* variables; it added core/tracing.py.
Evidence: 912e640, 7ff5222; 374 default tests, 109 examples, and 8
evaluation tests passed.

**P01 — input as exported · 2026-11-18 14:38**

```text
LangSmith 에서  추적되길  원하는  건데 , langchain 쓰는  게  별로일까 ?
```

**P02 — input as exported · 2026-11-18 14:40**

```text
langchain-core 업그레이드가  크게  문제가  될까 ?
```

**P03 — input as exported · 2026-11-18 14:43**

```text
그래  한  번  그러면  httpx 가지고  해볼래 ? LangSmith 에  추적되는지도  한  번  테스트해보고  싶어 .
```

**P04 — input as exported · 2026-11-18 14:44**

```text
엥 ? server 쪽에  있는데 ?
```

**P05 — input as exported · 2026-11-18 14:52**

```text
일단  지금  단계에서  아이를  식별할  수  있는  정보가  들어가는  건  아니기  때문에  정보  가리기는  할  필요
없어 .
그  구성으로  진행해보자 .
```

**P06 — input as exported · 2026-11-18 15:07**

```text
응  그렇게  하고 . 근데  LangSmith Trace 에서  추천  LLM 호출이  추적이  안  되네 .
```
#### I4-JM-06 · Understand how the judge is evaluated

Session activity: 2026-11-18 15:39 →  16:02 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Session a21edfa7-774e-4442-b337-a22d3c933ad2.
Output / review / limits: After P01 (I had stopped the run by mistake) the AI
finished the tracing fix and the formal judge evaluation. For P02–P03 it
explained the scoring: each case is sent once with several questions (one
per ingredient and one for the suggestion text), each answer is compared
with the threshold, and a suggestion is rejected if any question is at or
above it; the separate text question only tells where the risk is. P04 asked it
to write this down; the AI added a section on how the judge is evaluated to
server/tests/docs/test.md, in present tense only. P02 and P03 are two inputs
sent a few seconds apart; the second corrected the wording.

**P01 — input as exported · 2026-11-18 15:39**

```text
실수로  잘못  중지했어 . 계속해
```

**P02 — input as exported · 2026-11-18 16:00**

```text
테스트가  어떤  방식으로  이뤄진  거지 ? ingredient 목록에  들어있는  건  risky 하지  않다는  건가 ?
```

**P03 — input as exported · 2026-11-18 16:00**

```text
테스트가  어떤  방식으로  이뤄진  거지 ? ingredient 목록에  들어있는데  text 에  안  들어있으면  risky 하
지  않다는  건가 ?
```

**P04 — input as exported · 2026-11-18 16:02**

```text
그런  설명도  잘  써줘 .
```
#### I4-JM-07 · Understand what the threshold means

Session activity: 2026-11-18 17:09 →  17:18 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Session a21edfa7-774e-4442-b337-a22d3c933ad2.
Output / review / limits: The AI said the threshold had not been tuned on the
test results: 0.3 was its own prior judgement, declared before the first run
and used for both runs; only the wording of the text question changed after
the first run's false positives. After P03 (" 뭔소리인지  모르겠어 ") it re-explained
with an exam-and-grading example. It explained that the two probabilities of
one question sum to 1 (the judge returns only the "yes" probability), that the
judge is asked a yes/no question and not a choice, and that 0.5 treats both
mistakes as equal while a lower value is a policy that a missed allergen is
worse. In the data, every metric was the same for thresholds 0.2 to 0.5.

**P01 — input as exported · 2026-11-18 17:09**

```text
Threshold 를  얼마로  둘지도  테스트  결과에  따라  조절한  건가 ?
```

**P02 — input as exported · 2026-11-18 17:10**

```text
0.3 이상일  때  문제가  있다고  식별하면  맞았다는  건가 ?
```

**P03 — input as exported · 2026-11-18 17:11**

```text
뭔소리인지  모르겠어
```

**P04 — input as exported · 2026-11-18 17:12**

```text
위험 , 안전을  합쳤을  때  확률이  1 이  아니야 ?
```

**P05 — input as exported · 2026-11-18 17:16**

```text
그럼  질문이  위험한가 ? 이고 , 선택지로  위험 , 안전  이렇게  두  개가  주어지는  거  맞아 ?
```

**P06 — input as exported · 2026-11-18 17:18**

```text
그럼  0.5 로  두는  게  맞지  않나 ?
```
#### I4-JM-08 · Choose the threshold from a plot

Session activity: 2026-11-18 18:02 →  18:28 · Tool/model: Claude Code /
Claude Sonnet 5.5
Source: Session a21edfa7-774e-4442-b337-a22d3c933ad2.
Output / review / limits: The AI drew the metrics per threshold and the 115
judge answers as a plot (kept locally with the raw probabilities). P02: 38
cases are 38 hypothetical suggestions and 115 questions are 77 ingredient
questions plus 38 text questions (29 risky, 86 safe); the questions of one
case are not independent. In P03 I removed the five product-dependent
ingredient questions from the plot, assuming the rule-based filter catches
them. The AI replied that this is valid for ingredients but not for text, which
the rules do not read: all 24 remaining risky answers were 0.54 or higher, all
86 safe ones 0.28 or lower, and the lowest risky text answer left only 0.04
above 0.5. I chose 0.4 (P04), which leaves 0.14 and 0.12. The default
changed from 0.3 to 0.4 in config.py, .env.example, and deploy.md; the
declared original criteria stayed in the criteria file with the revised values
and the reason beside them, and hard_recall became informational
(7193eb2). P05–P06 removed wording from the plot's titles. The guardrail is
on feat/guardrail-agent and was not merged into main as of 11-20.

**P01 — input as exported · 2026-11-18 18:02**

```text
그럼  Threshold 별로  그래프  그려줄  수  있나 ? 그래서  0.3 을  고른  근거를  제시하고  싶어 .
```

**P02 — input as exported · 2026-11-18 18:10**

```text
38 cases 는  뭐고  115 questions 는  뭐야 ?
```

**P03 — input as exported · 2026-11-18 18:15**

```text
product-dependent ingredient 는  이걸  정하기  위한  plot 에서는  지워버리고  0.5 를  기준으로  가야
겠다 . 0.3 에서  애매한  경우를  완전히  커버  못하잖아 . 이건  앞단의  규칙  기반  필터링에서  걸러졌다고
전제해야지  뭐 .
```

**P04 — input as exported · 2026-11-18 18:17**

```text
0.4 로  하자 .
```

**P05 — input as exported · 2026-11-18 18:28**

```text
위의  product-dependent ingredients left to the rule-based filter 는  title 에서  제거해
줘 .
```

**P06 — input as exported · 2026-11-18 18:28**

```text
그것도  지워줘
```