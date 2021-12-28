# How to use the AI TTS
### From a donator's prospective.

AI TTS uses the [uberduck.ai API](https://uberduck.ai/#mode=tts-basic), which basically means there are a **TON** of voices you can use with this bot.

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

Another error that is somewhat common is that you include a `:` inside of your message, when its not being used to separate a voice and a message. This is why you **should not** use the `:` character inside of your message when you aren't separating a voice and a message.


# New Features!

## Multiple Voices
As of 2.0.0, multiple voices are now available! All you have to do is separate each voice by doing `||`.
For example:
```
ninja: hello everyone || spongebob: me next, me next! || pokimane: ratio
```

## Playsounds!
As of version 2.1.0+, playsounds are now available in the AI TTS Donations program! You separate voices and playsounds still by using `||`! Right now, all of the playsounds are from the first 99 playsounds [here](https://www.101soundboards.com/boards/34989-tts-sounds) (all of the ones highlighted in purple/blue at the top. also ignore the instructions on that page, and use the instructions on this one).

Example:
```
ninja: hey guys! i'm ninja real ninja. || (1) || ninja: that's no good! || spongebob: sonic!
```