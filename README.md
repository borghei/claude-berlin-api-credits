# Your $50 Claude API credits: how to get them and use them

**Claude Community Berlin**

Every attendee can claim **$50 in Claude API credits**. Claiming takes two minutes. The credits usually arrive **within minutes** (by email), at most 1–2 business days.

**Claim page:** scan the QR code on the slides (ask a host if you missed it). **Open until 11 December 2026.**

---

## ⚠️ Three things to know first

- **API only.** The credits work with the Claude API (Console, Workbench, Claude Code with an API key, your own code). They do **not** add anything to a claude.ai Pro or Max subscription.
- **One person, one claim.** Claim once, from one account. There are automatic fraud checks: if you apply from several accounts or profiles, you get blocked. Nobody can fix a wrong claim afterwards, so check the organization before you submit.
- **The credits go to an organization**, not to you as a person: the one shown on the form.

---

## 1. Sign in to the Claude Console

Go to **[platform.claude.com](https://platform.claude.com)** (console.anthropic.com takes you to the same place) and sign in, or create an account.

> The Console is not the same as the claude.ai chat app. It's where API credits and API keys live. You can use the same email for both.

New accounts get an organization automatically. If you belong to more than one organization (for example a work one), switch to the one you want the credits in **before** you open the claim page: the switcher is bottom left in the Console. You can see your organization under **Settings → Organization**.

![The Organization page in Settings](img/01-organization-id.png)

## 2. Fill in the claim form

Open the claim page (QR code on the slides) while you're signed in.

![The claim form: organization, name and products](img/00-claim-form.png)

- **Applying as**: check it's your email. If not, click *Log out* and sign in with the right account.
- **Organization**: filled in for you from your Console login. Check it's the right one.
- **First and last name**: filled in, change them if needed.
- **Which Anthropic products do you currently use?** Tick what's true for you.

Click **Submit application**. Once. You'll see **Application submitted**, and you'll get an email when the credits are granted.

![Application submitted](img/06-application-submitted.png)

## 3. Check your email, then your balance

You'll get an email, **Your Claude API Credits**, usually within minutes (at most 1–2 business days). It may say the credits come in tranches: the rest unlocks as you spend. Then go to **Settings → Billing**: under **Promotional credits** you should see a new line, **$50.00 of $50.00**, granted today. They expire **6 months** after they're granted.

![The Billing page showing a $50 promotional credit](img/05-credit-balance.png)

If nothing arrives after two business days, see [Troubleshooting](#troubleshooting).

## 4. Create an API key (only if you want to use the credits outside the Console)

You don't need a key to try things in the Console's Workbench. You do need one for Claude Code or your own code.

Go to **Settings → API keys** and click **Create key**, top right.

![The API keys page with the Create key button top right](img/02-create-key-button.png)

The Console asks where your code runs. Choose **Somewhere else** to get a classic API key.

![The Connect to the Claude API dialog, with Somewhere else highlighted](img/03-where-does-your-code-run.png)

Fill in the form:

![The Create API key form](img/04-create-key-dialog.png)

- **Name**: anything, for example `berlin-workshop`.
- **Expires**: **30 days** is a good choice. A key that expires by itself is one less thing to clean up.
- **Linked account**: you.
- **Scope**: the default workspace is fine.

Click **Create key** and copy the key straight away. **It's only shown once.**

---

## 5. Use the credits

### No code: the Workbench

In the Console, open **Workbench** (also called Playground) and start prompting. Everything you run there is paid from your credits.

### With Claude Code: the easy way (recommended)

Let Claude set it up for you. Your key never goes into the chat. You paste it into a file yourself.

1. Create a folder for your project and start Claude Code in it.
2. Copy this prompt and paste it into Claude Code:

```text
I got Anthropic API credits at a workshop. I want Claude Code in this folder
to use my API key instead of my Claude subscription. Please set it up safely:

1. Create a file called .env in this folder with one line:
   ANTHROPIC_API_KEY=
   Leave the value empty. I will paste my key in myself.
2. Make sure .env is listed in .gitignore (create .gitignore if it doesn't
   exist), so my key is never committed.
3. Create or update .claude/settings.local.json in this folder with an
   "apiKeyHelper" that reads the key from that .env file, using the full
   path to the file. Keep any settings that are already there.
4. Never open, print or ask me for my key, and don't read .env after I
   fill it in.
5. When you're done, give me short, simple steps: open .env, paste my key
   right after the = sign, save, quit Claude Code, start it again in this
   folder, and run /status to check that it now says the API key is in use.
```

3. Open the new `.env` file, paste your key right after `ANTHROPIC_API_KEY=` (no spaces, no quotes) and save.
4. Quit Claude Code (`/exit`) and start it again **in the same folder**. If it asks whether to use the API key, say yes.
5. Run `/status`. You should see the API key in use, not your Claude Pro or Max login.

This only applies to that folder. Everywhere else, Claude Code keeps using your normal subscription.

> On Windows, this works in WSL or Git Bash. If you're on plain Windows and it doesn't work, use the manual way below or find one of the hosts.

### With Claude Code: the manual way

By default Claude Code uses your Claude Pro or Max subscription, and the credits just sit there. To spend the credits instead, set the key in the terminal where you run Claude Code:

```bash
export ANTHROPIC_API_KEY=sk-ant-...   # the key from step 4
claude
```

Inside Claude Code, run `/status`. If you see `API key: ANTHROPIC_API_KEY`, you're spending the credits. If you still see your Claude Pro or Max login, the variable didn't reach that terminal. Set it again and restart Claude Code.

To go back to your subscription:

```bash
unset ANTHROPIC_API_KEY
```

> Set the key in the terminal you're working in, not in `~/.zshrc`. You'll probably want your subscription back tomorrow.

---

## Troubleshooting

| What you see | Why | Fix |
|---|---|---|
| No email or credits yet | It can take up to 1–2 business days | Check again later; don't submit again |
| Still $0 after two business days | You may be looking at a different organization | Check the organization switcher, bottom left in the Console |
| The form shows the wrong email or organization | You're signed in with another account, or another org is selected | Log out or switch the organization in the Console, then reopen the claim page |
| `/status` still shows your Claude Pro or Max login | The key isn't reaching Claude Code | Easy way: check the key is saved in `.env` right after the `=`, then restart Claude Code in that folder. Manual way: run `echo $ANTHROPIC_API_KEY`; if it's empty, set it again and restart Claude Code |

---

## Two rules

- **Never share your API key.** Not in a chat group, a screenshot, a gist or a repo. If it leaks, delete the key in the Console right away and create a new one.
- **The credits are yours to keep.** Whatever you don't spend stays in your organization for 6 months. Go build something.

---

Questions on the night? Find Amin or one of the hosts.
