# The Importance of Privacy
During the last project of the minor I was (actually still am) working on an app called PraPla together with two other students. This is an app for children between 4-7 year old that don't speak Dutch very well. This app helps them learning and pronouncing Dutch words. It is a very fun and interesting project to work on, but what was surprisingly new to me was the importance of privacy. This project was for me the first time that I needed to take privacy into account with almost every decision.

Prior to this project I've never had to do privacy research for every added piece of tech. That's why I decided to write an article about what I learnt about privacy during this project.

## Starting with Research
It is important to start research very early in the process of developing an app. It makes very much sense, but there is much research to be done. PraPla uses voice recognition to listen to the user, and check if they pronounce words correctly. 

We had to check if [MDN Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) recognised Dutch well enough and we needed to find out at least the following aspects of the privacy:
- `What happens to the recordings?`
- `Is the data traceable to a person?`
- `Who's the owner of the data`

If the API was not secure enough we needed to look for alternatives. As a team we did research and it turned out it was secure enough, but I learned that what happens to your data isn't always very clear and can be complicated. It turned out that the MDN API used the [Google Cloud Speech API](https://cloud.google.com/speech-to-text/?hl=nl&utm_source=google&utm_medium=cpc&utm_campaign=emea-nl-all-nl-dr-bkws-all-all-trial-b-gcp-1010042&utm_content=text-ad-none-any-DEV_c-CRE_170509277516-ADGP_Hybrid%20%7C%20BKWS%20-%20BMM%20%7C%20Txt%20~%20AI%20%26%20ML%20~%20Speech-to-Text%23v2-KWID_43700053286789254-aud-606988878694%3Akwd-31931985581-userloc_9065174&utm_term=KW_%2Bgoogle%20%2Bspeech-NET_g-PLAC_&ds_rl=1242853&ds_rl=1245734&ds_rl=1242853&ds_rl=1245734&gclid=CjwKCAjw2ZaGBhBoEiwA8pfP_q5AD5zfCB7qzUW16GerwnUhi1dwab_bPT37Wz07rj3nX6H_SEXVUhoCmbEQAvD_BwE&gclsrc=aw.ds) behind to handle the speech to text. Our client told us in our first meeting that the Google API isn't secure enough to use, so that wasn't a good sign. Luckily MDN strips all of the users personal data before sending the audio to Google, so only the transcript was being saved by Google.