If you want to help translate Mastodon into your language, here is how:

There are two parts to Mastodon, the server and the web client. The translations for the web client are in `app/assets/javascripts/components/locales`. To create a new one:

1. Create a file `es.jsx` (for Spanish) in that folder. Copy the contents of `en.jsx` to it
2. Translate the right-side values into your language (change `en` into the appropriate language code, e.g. `es`, in the file)

To translate the server-side, the translations live in `config/locales` and are divided into different files. Since Devise and Doorkeeper are popular libraries, there may already be translation files for them for your language available on the Internet. For your language, make copies of `en.yml` and `simple_form.en.yml` and replace `en` with whatever the two-letter code is for your language (e.g. `es` for Spanish, `nl` for Dutch), and translate the right-side values into your language.

You can then add the files to git and submit a pull request.