# The Importance of Privacy
During the last project of the minor I was (actually still am) working on an app called PraPla together with two other students. This is an app for children between 4-7 year old that don't speak Dutch very well. This app helps them learning and pronouncing Dutch words. It is a very fun and interesting project to work on, but what was surprisingly new to me was the importance of privacy. This project was for me the first time that I needed to take privacy into account with almost every decision.

Surprisingly didn't have much knowledge about privacy prior to this project. That's why I decided to write an article about what I learnt about privacy during this project.

## Starting with Research
It is important to start research very early in the process of developing an app. It makes very much sense, but there is much research to be done. PraPla uses voice recognition to listen to the user, and check if they pronounce words correctly. We [MDN Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)

In the first week we needed to find out at least the following aspects of the privacy:
- `What happens to the recordings?`
- `Is the data traceable to a person?`
- `Who's the owner of the data`





Students that worked on the project before us used the [Google Cloud Speech API](https://cloud.google.com/speech-to-text/?hl=nl&utm_source=google&utm_medium=cpc&utm_campaign=emea-nl-all-nl-dr-bkws-all-all-trial-b-gcp-1010042&utm_content=text-ad-none-any-DEV_c-CRE_170509277516-ADGP_Hybrid+%7C+BKWS+-+BMM+%7C+Txt+~+AI+%26+ML+~+Speech-to-Text%23v2-KWID_43700053286789254-aud-488003287395:kwd-31931985581-userloc_9065174&utm_term=KW_%2Bgoogle%20%2Bspeech-NET_g-PLAC_&ds_rl=1242853&ds_rl=1245734&ds_rl=1242853&ds_rl=1245734&gclid=CjwKCAjw2ZaGBhBoEiwA8pfP_rMNCkhpfCiJj1lq_ozGQn6ibY09woJ0gQ9plCbftRq2GoTyAl2SNxoC29AQAvD_BwE&gclsrc=aw.ds). They found out that the data of the user wasn't very secure and private, so now it was our turn. 

Before we did anything else we needed to find out if the  was secure enough to use for the app, and if not we needed to look for alternatives. It turns out that it isn't the most easy task to read the fine print to find out everything about what happens with your data.