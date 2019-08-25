# Table of Contents

1. Creating the survey
2. Convert survey to json
3. Configure the app to use the json-formatted survey
4. Publish your survey

## 1. Creating the survey

You can create the survey with https://www.kobotoolbox.org/

Or you can follow [Input Data Preparation](https://github.com/e-mission/e-mission-phone/tree/rk-unsw/survey-resources#input-data-preparation)

## 2. Convert survey to json

You can simply convert survey the json with [xform-transformer](https://github.com/e-mission/e-mission-phone/tree/rk-unsw/survey-resources#usage).

## 3. Configure the app to use the json-formatted survey

1. Put jour json inside `./www/json` [directory](https://github.com/e-mission/e-mission-phone/tree/rk-unsw/www/json).
2. Open `./www/js/survey/enketo-survey.js`
3. Search for the definition of `initConfirmSurvey` function.
4. edit `form_location` value to `json/<your-file>.json`

## 4. Publish your survey

To publish your survey, simply make a pull request to [e-mission/e-mission-phone](https://github.com/e-mission/e-mission-phone).

Enjoy!