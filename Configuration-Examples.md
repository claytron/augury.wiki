Some configuration examples that can be used to make augury even more fun.

## Modern Seinfeld

This is the account that inspired this gem to be created.
It has a specific format for annotating the characters.

We can use the following series of regexes to make things more legible.

```yaml
attribution: true
apply_transforms: true
width: 72
transforms:
  seinfeldtoday:
    -
      - !ruby/regexp /J:\s*|JERRY:\s*/
      - "\n\nJerry: "
    -
      - !ruby/regexp /G:\s*|GEORGE:\s*/
      - "\n\nGeorge: "
    -
      - !ruby/regexp /E:\s*|ELAINE:\s*/
      - "\n\nElaine: "
    -
      - !ruby/regexp /K:\s*|KRAMER:\s*/
      - "\n\nKramer: "
    -
      - !ruby/regexp /GF:\s*/
      - "\n\nGirlfriend: "
```

Will turn a tweet like this:

```text
When the WiFi George usually steals suddenly has a password, he becomes addicted to trying to “hack” in. J:“Just get your own!” G:“NEVER!"
```

To This fortune:

```text
When the WiFi George usually steals suddenly has a password, he becomes
addicted to trying to “hack” in.

Jerry: “Just get your own!”

George: “NEVER!"

-- Modern Seinfeld
```

## Shit User Stories

This is another very structured account.
And as of this writing, also an active account, so it can provide new content over time.

We can add a bit of spacing and get rid of the dashes on subsequent lines to make it a bit more readable in the terminal.

```yaml
attribution: true
# Have to enable links to get any tweets from this account
links: true
# Then just remove them all
remove_links: true
transforms:
  shituserstories:
    -
      - !ruby/regexp /(i want to)/i
      - "\n\\1"
    -
      - !ruby/regexp /(so that)/i
      - "\n\\1"
    -
      - "\n– "
      - "\n"
```

Will turn a tweet like this:

```text
As a...
– user in need of support
I want to...
– provide my name, email, date of birth, account number, and mother’s maiden name in a pre-chat form, and then confirm them all again via chat with the rep
So that...
– they know for certain I am who I say I am https://t.co/8PU2fz5Ugf
```

To This:

```text
As a...
user in need of support

I want to...
provide my name, email, date of birth, account number, and mother’s
maiden name in a pre-chat form, and then confirm them all again via
chat with the rep

So that...
they know for certain I am who I say I am
```

## Global Text Replacement

Apply classic web extension logic to all tweets.

```yaml
global-transforms:
  -
    - !ruby/regexp /the cloud/
    - 'my butt'
```
