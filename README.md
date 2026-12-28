# Install SportsPicker for your club

This guide takes you from nothing to a working SportsPicker site for your club. You need a laptop and a credit card. You do not need to be a developer.

When you finish, you will have one web address (a URL) that you can send to your members. An invented league is already running on it, so members can make picks right away once you have added them (section 7).

The whole install takes about 30 minutes of your time. Most of that is waiting.

## 1. What it costs

SportsPicker runs in your own Amazon Web Services (AWS) account. AWS bills you directly.

- Expect about $16.50 to $17.50 a month.
- Most of that, about $14 to $15, is the database. Three stored secrets cost 3 x $0.40. Each of the remaining items is under $1. The sign-in service for email sign-in adds no charge at club size.
- The AI member (section 8) is optional. Its model use is billed by Anthropic or AWS, within the monthly budget you set for it.
- The install sets a $20 monthly budget. AWS emails you when you reach 80% and 100% of it.
- Deleting the install stops the charges. Section 12 shows how.

Your club starts with a demo, made of invented teams and fighters: a football season, a basketball season and a fight night, all counting towards one championship, and a basketball playoff bracket to pick series by series. It runs for about 3 weeks from the day you install.

## 2. Create an AWS account

Skip this section if your club already has an AWS account.

1. Go to <https://aws.amazon.com> and click **Create an AWS Account**.
2. Enter an email address and a name for the account. Use a club email address that more than one person can read, so the account does not depend on one person.
<!-- screenshot: the AWS sign-up page with the email and account name fields -->
3. Check your email for a verification code and type it in.
4. Choose a root password. This is the master password for the account. Store it in a password manager.
5. Choose **Personal** or **Business** when asked. Either works. Fill in your name, address and phone number.
6. Enter your credit card. AWS may charge a small amount to check the card.
7. Verify your phone number when asked.
8. Choose the **Basic support - Free** plan.
<!-- screenshot: the support plan page with Basic support - Free selected -->
9. Wait for the "Your account is ready" email. This can take a few minutes. Sometimes it takes a few hours.
10. Sign in at <https://console.aws.amazon.com> as the **Root user**, with the email and password from step 2 and step 4.
<!-- screenshot: the AWS sign-in page with Root user selected -->

### Turn on a second sign-in check

AWS strongly suggests this. Click your account name at the top right, then **Security credentials**, then **Assign MFA device**. Follow the prompts to link an authenticator app on your phone.

### Pick your region and stay in it

AWS runs in many places around the world. Each place is a **region**. New AWS accounts are locked to one region, and you must install in that one.

1. Look at the top right of the console, next to your account name. It shows a region name such as "N. Virginia" or "Ohio".
2. Click the name. A list of regions opens.
3. Pick the region your account is set to. If you have not changed anything, the one already showing is the right one.
<!-- screenshot: the region menu at the top right of the AWS console, with the current region highlighted -->

Stay in that region for the rest of this guide. Every time you come back to the console later, check the region first. If your site "disappears", you are almost always looking at the wrong region.

## 3. Click Launch SportsPicker

Make sure you are signed in to the AWS console and the right region is showing. Then click this button:

[![Launch SportsPicker](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateURL=https://sportspicker-releases.s3.us-east-2.amazonaws.com/v0.1.19/deployer.template.json&stackName=SportsPicker-deployer)

The AWS CloudFormation page opens. CloudFormation is the AWS tool that builds everything for you from a ready-made recipe. The recipe is already loaded.
<!-- screenshot: the CloudFormation quick-create page with the template loaded and the stack name SportsPicker-deployer -->

Leave the stack name as `SportsPicker-deployer`.

## 4. Fill in the fields

You will see a short form. Five fields matter.

| Field | What to type |
| --- | --- |
| **ClubName** | Your club's name, for example `Riverside Picks Club`, up to 64 characters. Members see this on the site. |
| **AdminUsername** | The name you will use to log in as administrator. |
| **AdminPassword** | A password for the administrator. It must be at least 12 characters. Store it in a password manager. |
| **BudgetEmail** | The email address that receives the cost alerts. Use one you read. |
| **SportsDataKeySecret** | Type the word `none` exactly as shown, in lowercase. |

About `SportsDataKeySecret`: this is where a paid sports-data key would go, and you do not have one yet. Typing `none` tells the install to run on the invented league only.

<!-- screenshot: the filled-in parameters form with the five fields completed (password hidden) -->

Below the parameters, the **Permissions** section has a box called **IAM role - optional**. Leave it empty and do not pick anything from its list. The install creates every role it needs by itself. A role chosen here would be used instead of your own login, and the install can fail partway through.

<!-- screenshot: the Permissions section with the IAM role box left empty -->

Scroll to the bottom. Under **Capabilities**, tick the box that says:

> I acknowledge that AWS CloudFormation might create IAM resources.

IAM is how AWS controls who and what is allowed to do things. The install creates the permissions that SportsPicker needs to run. Without this tick, the install cannot start.

<!-- screenshot: the Capabilities section with the IAM acknowledgement box ticked -->

Click **Create stack**.

## 5. Wait about 20 minutes

The next page shows your stack with the status **CREATE_IN_PROGRESS**. This is normal.

- It takes about 15 to 20 minutes. The database takes the longest.
- Click the **Events** tab to watch each piece being built. New lines appear as it goes.
- Click the refresh icon now and then. The page does not always update itself.
- You can close the tab and come back. Your stack stays in the CloudFormation list.

<!-- screenshot: the stack page showing CREATE_IN_PROGRESS with the Events tab open -->

You may see a second stack appear, named `CDKToolkit`. That is an AWS helper stack the install needs. Leave it alone.

When the status changes to **CREATE_COMPLETE**, the install is done.

If the status turns red and says anything with FAILED or ROLLBACK, go to section 14.

## 6. Find your site address

1. Click your `SportsPicker-deployer` stack.
2. Click the **Outputs** tab.
3. Find the row named **SiteUrl**. The value is your site's address.

<!-- screenshot: the Outputs tab with the SiteUrl row highlighted -->

Bookmark it. This is the address you send to your members.

To log in as administrator, add `admin/` to the end of the address. For example, if the SiteUrl is `https://example.cloudfront.net/`, the admin page is `https://example.cloudfront.net/admin/`. Use the AdminUsername and AdminPassword you chose in section 4.

An administrator who was invited by email logs in the same way: open the site address plus `admin/`, then click **Sign in with your email**.

<!-- screenshot: the admin login page -->

## 7. Add your members

Members do not sign themselves up. You add each one from the admin pages, in one of two ways: invite their email address (the usual way), or create an account for them with a temporary password. A current install includes a sign-in service (Amazon Cognito) that handles the email route. An older install gains it with the update described in section 9.

### Invite by email

1. Log in at your SiteUrl plus `admin/` and click **Members**.
2. Under **Invite by email**, type the member's email address and choose **Member** or **Admin**. No role is chosen for you. Click **Invite**.
3. A green message tells you to pass on the site address and ask them to choose **Sign in with your email** with this address. The invitation appears under **Pending invitations**. If you invited the wrong address, click **Revoke** beside it and confirm.
<!-- screenshot: the Members page after inviting, with the Pending invitations table -->

SportsPicker sends no email itself. You send the member your SiteUrl, by whatever means you normally would.

The member then:

1. Opens the SiteUrl and clicks **Sign in with your email**, the button under the username and password form.
2. The first time, registers with the sign-in service using the address you invited, and confirms it from a verification email the service sends. The service asks for a first and last name. Those are the name the club sees on the leaderboards, so ask members to enter the names they want shown. Those pages belong to the sign-in service, not to SportsPicker, so they look the way the service makes them.
3. Returns to the site signed in, as a member of your club in the role you chose. The invitation leaves the pending list and the member appears in the members list.

Later visits use the same button and the password the member chose with the service. Capital letters in the address do not matter.

An address you have not invited can still register with the service, but when it comes back to the site it is told it has not been invited and gets no account. Invite it and ask the person to try again.

The sign-in service sends its verification emails from a default sender that allows about 50 emails a day. Plan around that limit: if you invite a whole club in one evening, spread the invitations over several days.

### Add a member with a temporary password

Use this for someone who cannot receive email at an address you can invite.

1. Under **Add Member**, type the username the member will sign in with (for example `jane` or `jane.smith`), choose **Member**, and click **Add**.
2. A green box shows **Created an account for jane** and a **temporary password**. Copy it and give it to Jane now, by whatever means you would use for a password. It is shown only this once; if you lose it, use **Reset password** beside the member's name to make a new one.
<!-- screenshot: the Members page after adding a member, with the temporary password box -->
3. Click **Done, I have passed it on**.

Jane then goes to the SiteUrl, signs in with her username and the temporary password in the form on the sign-in page, and is asked to choose her own password before she sees anything else. The temporary one stops working as soon as she has.

If you type a username that already has an account (someone who was a member before, say), they are added to the club as they are, with the password they already have.

Choosing **Admin** instead of **Member** makes the new account a second administrator, who can do everything you can. It is worth having one: the site will not let the last administrator step down, and a second administrator can still run the club if you lose your password.

### Changing a password

A member with a username and password can change their own password: click **Change password** at the bottom of the menu, type the current password and the new one twice. Every other place they were signed in is signed out when they do. A member or administrator who signs in with their email has no password in SportsPicker, so neither the member site nor the admin site offers this, and the page does nothing for them.

### Forgot password

What to do depends on how the person signs in.

- **Signs in with their email.** The sign-in service's own page has the link to reset the password. The member clicks **Sign in with your email**, then uses the reset link on the page that opens. The reset is the service's, not SportsPicker's.
- **Signs in with a username and password.** An administrator opens **Members**, clicks **Reset password** beside the person's name, confirms, and gives them the temporary password it shows. They choose their own at the next sign-in. SportsPicker sends no email, so there is no reset link.
- **The administrator you created at install.** No other administrator can reset this one, because it also has access to the whole install. Reset it from your AWS account, as below.

#### Reset the install's own administrator password

1. Open the ops function in the AWS console: follow steps 1 to 5 in section 10.
2. In the **Event JSON** box, replace everything with the text below, using the AdminUsername you chose at install:

   ```json
   {"argv": ["reset-password", "your-admin-username"]}
   ```
3. Click **Test** and open the **Details** under the result. Check for `"exit_code": 0`. The `stdout` text shows the temporary password, this once. Copy only the password itself, not the `\n` after it.
4. Go to your SiteUrl plus `admin/`, sign in with the temporary password, and choose your own.

This needs v0.1.20 or later; an older version answers that the command is not available. Update first (section 9).

## 8. Set up the AI member (optional)

SportsPicker can add AI agents to your club: an AI player that makes its own picks, and helpers that suggest picks or recap a round. They are off until you set them up, and they cost money only when they run, within a monthly budget you choose.

Your admin page shows the exact line to run. Log in at your SiteUrl plus `admin/` and click **AI**. Under **Not set up yet** is a line that starts with `curl`, and a **Copy** button beside it.

First, choose who answers the AI's questions:

- **Anthropic**: Claude through Anthropic's own service. You need an organization in the Claude Console (<https://platform.claude.com>) with prepaid credit on it. There is no API key to copy or store: your install proves who it is to Anthropic through your AWS account. This is the quicker start. **An Anthropic seat sends what its agents read (picks, standings, members' messages to an agent) to Anthropic as well as to your install.**
- **Amazon Bedrock**: Claude through your own AWS account, so nothing leaves AWS. A new AWS account can have its Bedrock limits held at 0. Setup checks this and tells you the free support case that lifts them, which can take a few days.

Then run the line in AWS CloudShell, a terminal built into the AWS console. It is already signed in as you, so there is nothing to install.

> Note for the guide author: the console clicks below are written from understanding and are to be confirmed against the real console before release.

1. Sign in to the AWS console and check your region is the one your install is in.
2. Click the CloudShell icon (`>_`) in the bar at the top of the console. A terminal opens at the bottom of the page. The first time, it takes a minute to start.
3. On your admin **AI** page, click **Copy**.
4. Paste the line into CloudShell and press Enter. It downloads the setup program for your version of SportsPicker and starts it.
5. Answer its questions. Each is asked once, and setup remembers what is done, so if you stop part way you can run the same line again and it carries on.

What it asks:

- **Provider**: `anthropic` or `bedrock`, as chosen above.
- **Turn on outbound web identity federation** (Anthropic only, once per AWS account): an account-wide AWS setting, off until you turn it on, that lets your install prove who it is to Anthropic. Setup explains it and turns it on only when you type `yes`.
- **Connect to Anthropic** (Anthropic only): setup prints three values. In a second browser tab, open the Claude Console at <https://platform.claude.com/keys/workload-identity>, click **Connect workload** and choose **AWS**. Paste the issuer URL, the role (paste it exactly, with nothing added) and the audience that setup printed. The Console then shows four IDs: organization, workspace, service account and federation rule. Paste each when setup asks. They are not secrets, and setup stores them in your AWS account.
- **About your organization** (Bedrock only, the first time in an AWS account): Anthropic's short use case form, which Amazon asks for before Claude can be used. Company name, website, who will use it, your industry and what it is for. Setup shows your answers and sends the form only when you confirm.
- **Model**: which Claude model. Setup lists the ones your account can call.
- **Seat name, samples and token limit**: the seat is the name your agents use for the model. Samples is how many times each decision is asked (more agree, more confidence, more cost). The token limit caps what one run may use.
- **Monthly budget in US dollars**: the most the club's AI may spend in a calendar month. When it is reached, the agents stop until the next month.

When setup finishes, reload the admin **AI** page. **Not set up yet** is gone, and you can create agents.

To change the setup later, open the admin **AI** page and click **Change the AI setup**. Copy the line there and run it in CloudShell the same way. To connect to a different Claude Console organization or workspace, add `--reconnect-anthropic` to the end of the line before you press Enter.

## Play from Claude (optional)

Members can add your club to the Claude app they already use, and then ask Claude about the games and have it help with picks. It works in Claude on the web, on the desktop and on the phone. It needs no setup from you and no key: Claude runs on the member's own Claude account.

As of December 2026, Anthropic's help pages say any Claude plan can add custom connectors, and a Free account can add one. A member on Free who already has one must remove it first.

To add the club, a member:

1. Signs in to the club's site and clicks **Add to Claude** (on the home page, and on the **Account** page).
2. In Claude, clicks **Add** to confirm the connector.
3. Clicks **Connect**. The club's own sign-in page opens. Sign in as usual.
4. Clicks **Allow**.

Claude's own button wording may differ slightly from these steps.

Claude can then do most of what the member can do on the site: read games and standings, make and change picks before they lock, and so on. An administrator who connects also lets Claude do administrator jobs for that club. Claude can't delete anything. For an administrator's changes that are hard to undo, such as cancelling a round, it asks first. It also cannot sign in for anyone, reset a password or suspend a member. Those stay on the site.

To disconnect, a member opens the **Account** page on the club's site and clicks **Disconnect** beside the Claude connection. A connection also ends by itself if the member changes their password, if an administrator resets it or suspends the member, or if Claude is not used for 30 days. Signing out of the site does not end it.

## 9. Update to a new version

When we publish a new version, the admin dashboard shows a notice: "Update available", with the new version number in a small badge beside it (for example `v1.2.0`), a **Release notes** link and an **Update** button.

1. Log in at your SiteUrl plus `admin/`.
2. Click **Update**. The AWS CloudFormation page for your stack opens. If AWS asks you to sign in, do so.
<!-- screenshot: the admin dashboard showing the "Update available" notice with its version badge and Update button -->
3. Choose **Update stack**, then **Make a direct update**.
4. Choose **Replace existing template**. The new template address is already filled in. Click **Next**.
5. On the parameters page, keep every value as it is. Do not change anything.
6. Leave **IAM role - optional** empty, as at install. Tick the IAM acknowledgement box again. It resets each time.
7. Click **Next**, then **Next**, then **Submit**.
<!-- screenshot: the Update stack parameters page with existing values kept -->

Wait for the status to read **UPDATE_COMPLETE**. If an update fails, your old version keeps serving until it is fixed. The stack undoes the update by itself and ends in **UPDATE_ROLLBACK_COMPLETE**. When the cause is fixed, run the update again.

If your install was made before email sign-in existed, the first update that includes it adds the sign-in service. You are not asked anything new.

An update does not change a demo you already have. An install made before v0.1.8 keeps its football-only demo, one made before v0.1.18 has no playoff bracket, and a demo you removed stays removed.

Do not load an older version's template to go back. An older version is not built to run on a database that a newer one has changed. Versions that know this change nothing on your site when asked to go back, even though the update finishes and says **UPDATE_COMPLETE**. If that happens, update again with the newer version's template.

Some versions can only be reached from a recent one. If the update fails with a message that it needs an earlier version first (for example "needs v1.2.0 or later"), nothing was changed: update to that version first, then to the new one.

Note on the password: do not type a new AdminPassword on the update page. A new password typed there is stored in the install's secret but never used, and the next update overwrites it. To change your admin password, sign in and use **Change password** (section 7).

## 10. Remove the demo

The demo is there so your members have something to play with: four contests in invented leagues and the championship over three of them. When your real season is ready, remove it. This removes all of it in one go, along with the invented members who play in it. Your own members stay.

This runs through a small helper program in your AWS account, called the ops function. You start it from the console.

> Note for the guide author: the exact console clicks below are written from understanding and are to be confirmed against the real console in Task 12.

First, find the function. Follow steps 1 and 2 below, then type `sportspicker-` in the search box above the function list. Your function is the one that ends in `-ops`. Its name is `sportspicker-<club-slug>-ops`.

For the curious, the club slug is built from your club name like this: it is made lowercase, each run of characters that is not a plain letter or digit (accented letters included) becomes a single `-`, dashes at the start and end are removed, and the result is cut to 30 characters, then any dash left at the end is removed again. For example, `Riverside Picks Club` becomes `riverside-picks-club`. You will need the slug for the event text below, and the function name shows it between `sportspicker-` and `-ops`.

Then:

1. In the console search bar at the top, type **Lambda** and open it.
2. Check your region is still the right one.
3. In the list, click the function named `sportspicker-<club-slug>-ops`.
<!-- screenshot: the Lambda function list with the ops function highlighted -->
4. Click the **Test** tab.
5. Under **Test event**, choose **Create new event**. Give it any name, such as `preview`.
6. In the **Event JSON** box, replace everything with the text below, using your own slug:

   ```json
   {"argv": ["purge-demo", "--club", "riverside-picks-club"]}
   ```
7. Click **Test**. Open the **Details** under the result. This is a preview. It lists what would be removed and deletes nothing. A green "Succeeded" banner alone does not mean the command worked. Look for `"exit_code": 0` in the result and read the `stdout` text.
<!-- screenshot: the Test tab with the preview event JSON and the result panel -->
8. If the list looks right, change the event JSON to add `"--yes"`:

   ```json
   {"argv": ["purge-demo", "--club", "riverside-picks-club", "--yes"]}
   ```
9. Click **Test** again. This time the demo data is deleted. It cannot be undone. Check for `"exit_code": 0` and read `stdout` again.

## 11. Take a snapshot before you delete (optional)

When you delete the install in section 12, the database is deleted for good. This includes your members, picks and scores. If you might want that data later, save a snapshot first.

1. In the console search bar, type **RDS** and open it.
2. Click **Databases** in the left menu.
3. Click the SportsPicker database.
4. Click **Actions**, then **Take snapshot**.
5. Give it a name such as `sportspicker-final`. Click **Take snapshot**.
<!-- screenshot: the RDS Actions menu with Take snapshot highlighted -->
6. Click **Snapshots** in the left menu and wait until the status is **Available**.

A snapshot keeps the database only. It does not keep the sign-in service, and email sign-ins do not survive deleting the stack. If you restore the data from a snapshot into a new install, members who signed in with their email cannot sign in again: a new invitation for their address is refused because they are already members, and their sign-in is refused too. Add each of them back with a temporary password under a new username (section 7).

A snapshot you keep costs a small amount each month. Delete it from the same Snapshots page when you no longer need it.

## 12. Delete SportsPicker

This stops the monthly charges.

1. Open the CloudFormation console and check your region.
2. Click the `SportsPicker-deployer` stack.
3. Click **Delete**, then confirm.
<!-- screenshot: the stack page with Delete button and confirmation dialog -->
4. Wait for the stack to disappear from the list. Expect 15 to 30 minutes, and sometimes longer. AWS shuts down the database and the site's web address (CloudFront) at its own pace, and the delete waits for both.

This removes everything the install created, including the database and the sign-in service. Your site stops working, and every member who signs in with their email loses that sign-in for good: a new install starts with an empty sign-in service, so each member would need inviting again. If you restore a snapshot into the new install, see the end of section 11 instead.

About `CDKToolkit`, the AWS helper stack from section 5: from v0.1.4 on, deleting SportsPicker leaves it in place, along with its storage bucket. The helper belongs to your AWS account, not to your club. Another SportsPicker install in the same account uses it, and so does any other tool there built with the AWS CDK. Removing it would leave them unable to update or delete their own stacks.

Which version decides this is the one your `SportsPicker-deployer` stack was last installed or updated with. With v0.1.3 or earlier, deleting removes `CDKToolkit` and its bucket if your install was the one that created them. If you share the AWS account with another install, update to v0.1.4 or later (section 9) before you delete.

If nothing else in your AWS account uses the helper, you can remove it yourself after the delete has finished:

1. Open the CloudFormation console and check your region.
2. Click the `CDKToolkit` stack, then **Delete**, and confirm. Wait for it to disappear from the list.
3. Deleting the stack keeps its bucket. In the console search bar, type **S3** and open it.
4. Find the bucket whose name starts with `cdk-hnb659fds-assets-` and ends with your region, for example `cdk-hnb659fds-assets-123456789012-us-east-2`.
5. Select it and click **Empty**, and follow the prompts. Then select it again, click **Delete**, and follow the prompts.

If you leave them, the bucket's storage is the only charge, usually a few cents a month or less.

## 13. Later

These are optional and are for when your club is ready.

**A paid sports-data key (SportsRadar).** The install wires the key up for scheduled imports of real game data. Those imports also need the sport to be configured, and this version of the install does not do that step, so a key alone does not change what your site shows yet.

1. Buy a key from SportsRadar.
2. In the console, open **Secrets Manager** and click **Store a new secret**. Choose **Other type of secret**, then open the **Plaintext** tab and paste only the key, with nothing else. Do not use the key/value tab, which stores the key in a form the site cannot read. Pick any name you like, for example `my-sportsradar-key`.
3. Open your stack in CloudFormation and choose **Update stack**, **Replace existing template** as in section 9.
4. Set `SportsDataKeySecret` to the secret's name (`my-sportsradar-key` in the example). Keep every other value.
5. Leave **IAM role - optional** empty, tick the IAM box and submit.

A stored secret costs about $0.40 a month.

**A custom domain** (such as `picks.yourclub.org`). This version does not support one. Your site lives at the SiteUrl address. We will say so here when that changes.

## 14. If it fails

Open the CloudFormation console and click your stack. Click the **Events** tab. The failed line is red. The **Status reason** column says what went wrong.

If the failure came from the build step, the status reason includes a link to the **build log**. Click it to see the full details. Send it to us if you ask for help.

The two most common causes on brand-new AWS accounts are below. Both are fixed by asking AWS support, which is free.

### "Your account must be verified" (CloudFront)

AWS holds back some services on new accounts until it checks them.

1. In the console, click the **?** icon at the top right, then **Support Center**, then **Create case**.
2. Choose **Account and billing**.
3. Choose the service **Account**, and the category **Other account issues**.
4. In the description, paste:

   > My CloudFormation stack failed with the error "Your account must be verified before you can add new CloudFront resources". Please verify my account so I can create a CloudFront distribution. This is for a small website for a sports club.

5. Submit the case. A reply usually arrives within a day. Once AWS confirms, go to section 3 and start again.

### CodeBuild limit of 0

AWS sometimes starts new accounts with no allowed build jobs.

1. Open **Support Center** as above and click **Create case**.
2. Choose **Service limit increase**, and the service **CodeBuild**.
3. In the description, paste:

   > My CloudFormation stack failed because AWS CodeBuild reports a concurrent build limit of 0 in my account. Please raise the concurrent builds limit to at least 1 in my region. This is for deploying a small website for a sports club.

4. Submit the case. When AWS confirms, start again from section 3.

### Stuck in UPDATE_ROLLBACK_FAILED

An update went wrong and the undo also failed. The stack is locked.

1. Open the stack in CloudFormation.
2. Click **Stack actions**, then **Continue update rollback**.
3. Confirm. Wait a few minutes. The stack returns to a normal state, and you can try the update again.

### A failed first install

If your first install ends in **ROLLBACK_COMPLETE**, the site is not running and the charges have stopped. The undo removes what the install had built so far, except the AWS helper stack named `CDKToolkit`: from v0.1.4 on it stays, for the reasons in section 12. With v0.1.3 or earlier it is removed if this install created it, and a `CDKToolkit` that was in your account before the install stays. Delete the failed stack (select it, then **Delete**), fix the cause above, then click the Launch button again.
