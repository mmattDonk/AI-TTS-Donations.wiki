## ⚠️ Disclaimer: **DO NOT** use the `:` character in your message.
### We use the `:` character to parse your Voice+Message, so **do NOT** use that character in your message, or else your TTS message will not work.

-----
# How to use the AI TTS
### From a donator's prospective.

AI TTS uses the [uberduck.ai API](https://uberduck.ai/#mode=tts-basic), which basically means there are a **TON** of voices you can use with this bot. There is a known issue at the moment where some voices don't load on the first time, so we are sorry if this happens, but this is a warning that this happens (https://github.com/mmattDonk/AI-TTS-Donations/issues/17).

## Syntax:
```
<voice>: <message>
```
(Replace <voice> with the voice, and <message> with your message.)

## Example:
```
drake: Hello the Twitch Chat on Twitch.tv
```

## Voices:
Since we are using uberduck, there are thousands upon thousands of voices to choose, while some of them do work (and work very well), some of them don't, so you can test them out on the uberdank website before you donate :)

1. Head on over to [uberduck.ai](https://uberduck.ai/)
2. Choose a voice! (There is a drop down for a category and the voice itself)
3. After testing the voice in the browser, the URL should say something along the lines of `https://uberduck.ai/#voice=<voice here>`
4. Use that voice code (for example `kanye-west-rap` or `drake`) in your TTS message.

### Note: Include () if a voice ID includes that.


## Errors/Fails
If a voice/message that you donated didn't sound right, or the TTS request failed, you can politely ask your streamer to redo your message with the `Test TTS` box on the UI. Of course, don't be annoying about it, and if they say no, don't get butthurt, but it is an option.


# New Features!

## Multiple Voices
As of 2.0.0, multiple voices are now available! All you have to do is separate each voice by doing `||`.
For example:
```
ninja: hello everyone || spongebob: me next, me next! || pokimane: ratio
```