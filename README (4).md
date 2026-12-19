# Uzhavan Thunai (உழவன் துணை) – AI Smart Agriculture Assistant

**Creators' Hunt – SDG-Based Project | SDG 2: Zero Hunger**

## Problem
Small farmers can lose crops because of delayed disease identification, poor planning and language barriers when seeking agricultural guidance.

## Solution
A mobile-friendly web app with four selectable languages:
- Tamil
- English
- Malayalam
- Telugu

It combines four demo modules:

| Module | Feature |
|---|---|
| NLP chatbot | Rule-based matching for common crop, symptom, fertilizer, pest, water, market and scheme questions |
| Voice assistant | Browser speech recognition and text-to-speech where the browser/device supports the selected language |
| Computer vision demo | Leaf-photo colour analysis using HSV colour segmentation, connected spot counting and crop-specific rule matching |
| Yield and crop planning | Sample-coefficient yield estimate and rule-based crop suggestions using crop, soil, rainfall, fertilizer, season and water inputs |

## Run
No installation is needed. Open `index.html` in a modern browser, or publish the repository using GitHub Pages.

## GitHub Pages
1. Open the repository's **Settings**.
2. Select **Pages**.
3. Choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`.
5. Save. The published URL will appear in the Pages section.

## Tech stack
HTML, CSS and JavaScript; HTML Canvas for image analysis; Web Speech API for voice input and spoken replies.

## How the modules connect
Leaf scan result → likely condition and severity → general treatment guidance in the chatbot → optional disease-loss adjustment in the sample yield estimate.

## Important limitations
- The leaf scan is a colour-rule demonstration. It does **not** use a trained CNN and must not be treated as a confirmed plant-disease diagnosis.
- Yield estimates use sample coefficients, not validated local farm data. They are demonstrations, not guaranteed predictions.
- Crop recommendations are simple rule-based suggestions. Local climate, soil tests, season and agricultural-officer guidance should be considered before making farm decisions.
- Malayalam and Telugu text responses are provided for the included common questions and interface. Unmatched questions may fall back to English. Full natural-language understanding and reliable translation in all four languages would require a multilingual AI/translation service or a larger verified knowledge base.
- Voice recognition and speech output depend on browser, operating-system and installed-language voice support. If voice is unavailable, users can type questions.
- Always confirm pesticide, fertilizer and treatment choices and doses with a local agriculture officer and product label.
- No payments or personal money data are handled.

## Team
- Karthika A – Department of AI & DS, Kalaignar Karunanidhi Institute of Technology, Coimbatore
- Vinesh S – Department of AI & ML (AIML)
- Badrinarayan – Department of Computer Science and Engineering (CSE)
- Shruthika – Department of Computer Science and Engineering (CSE)
