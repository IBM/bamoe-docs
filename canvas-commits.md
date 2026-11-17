
# DBACLD-199727 - Signed Commits for Enhanced Security in BAMOE Canvas

## TARGET AUDIENCE

- [x] **Developers** — Write Business Services in Java (Quarkus / Spring Boot), author Rules in DRL, embed Decisions and Workflows.
- [x] **Technical Business Analysts** — Author DMN Decisions and BPMN Workflows using open standards; collaborate with developers via Git.
- [x] **DevOps** — Deploy and operate Business Services on OpenShift/Kubernetes; own infrastructure (databases, OIDC, Kafka, Prometheus).
- [x] **Business Analysts** — Define business rules and decisions in the Canvas web app or spreadsheet Decision Tables, without writing code.

*Role definitions are based on the IBM BAMOE official documentation.*

---

## IMPACT ON EXISTING FEATURES AND DOCUMENTATION

- [ ] **Continuation of previous release work** — This change builds on, extends, or completes a feature that was partially shipped or introduced in an earlier release.
- [x] **New work** — This change is entirely new and has no direct predecessor in a previous release.

Commit signing is new, and nothing in the existing documentation becomes wrong because of it. Three areas need work: two existing pages need additions, and one new section is required.

1. **Connecting to a Git provider in BAMOE Canvas**
   - https://www.ibm.com/docs/en/ibamoe/9.5.x?topic=canvas-connecting-git-cloud-providers
   - The page covers connecting a Git account and does not mention commit signing. Connecting a Git account becomes step one of a two step wizard for Git providers where the DevOps team has enabled commit signing, so the page must document the second step, along with a note that the screen is unchanged for providers where commit signing is disabled.

2. **Configuring Git repository connections in BAMOE Canvas**
   - https://www.ibm.com/docs/en/ibamoe/9.5.x?topic=installing-dev-environment#canvas-gitrepo-config
   - This section describes the Git provider entries in the `KIE_SANDBOX_AUTH_PROVIDERS` environment variable. Add the `commitSigningEnabled` field to that description. Setting it to `true` adds the commit signing step to the connection screen for that Git provider. Leaving it out, or setting it to `false`, means Canvas displays nothing about commit signing for that Git provider.

3. **New section: signing your commits in BAMOE Canvas**
   - Nothing covers this today. It must cover creating a signing key, adding it while connecting a Git account, and uploading the matching public key to the Git provider.
   - It must also include a troubleshooting part for a commit that pushes successfully but displays as "Unverified". The two common causes are a public key that was never uploaded to the Git provider, and an email address on the key that does not match a verified email on the Git account.

---

## FEATURE DESCRIPTION

Canvas creates Git commits within your browser and pushes them to your Git provider. Those commits were previously unsigned, so a repository that requires signed commits rejected the push, and that repository could not be used from Canvas. Canvas can now sign every commit it creates, using a PGP (Pretty Good Privacy) key that you provide. Your Git provider then marks each commit as "Verified", and a repository that requires signed commits accepts the push. Commit signing is optional at two levels. The DevOps team decides whether to enable it for each Git provider, and each user then decides whether to add a signing key while connecting a Git account.

### WHAT IS THE FEATURE OR CHANGE?

Canvas signs the Git commits it creates. Signing is configured separately for each connected Git account, and once it is configured Canvas signs each commit automatically, with no further action from the user.

Connecting a Git account becomes a two step wizard for Git providers where the DevOps team has enabled commit signing. Step one is the existing access token screen, and its buttons now read "Set up commit signing" and "Skip and finish". Selecting "Skip and finish" connects the Git account without a signing key, exactly as before. For a Git provider where commit signing is disabled, connecting a Git account remains a single screen, and Canvas displays no signing options.

Step two accepts the signing key. You can paste the key into a text field or upload a key file, and your private key remains within your browser in both cases. Canvas reads the key and displays its key ID, the email identities on it, and its expiry date, so you can confirm that the correct key was added. A section titled "How do I create a signing key?" expands to display the commands that create one, for users who do not yet have a key.

Canvas validates the key as soon as it is added and reports any problem it finds. Some problems mean the key cannot produce a signature, and Canvas does not allow such a key to be saved. Other problems mean the key signs correctly but your Git provider cannot attribute the signature to you, and Canvas saves the key with a warning so that you can decide whether to continue. The section "ADDITIONAL DETAILS WORTH NOTING" lists both sets.

Step two also displays the public key that matches the private key you added, with a copy button and a link to your Git provider's signing keys page. Your Git provider requires that public key before it can mark any commit as "Verified".

Once the key is saved, Canvas signs every commit it creates on that Git account. This includes saving and syncing a project, creating a repository, creating a Gist or a Snippet, and using an Accelerator. Commits that Canvas created before the key was added are signed on the next push, so work committed before signing was configured is also signed.

A key that is protected by a passphrase requires that passphrase before it can sign. Canvas asks for it once per browser session, in a modal titled "Unlock your signing key", and retains it in memory until you close the browser. Selecting "Remember on this device" during setup stores the passphrase in the browser instead, and Canvas no longer asks for it. A key with no passphrase never opens the modal.

Each connected Git account displays whether commit signing is enabled for it, along with the key ID in use.

![A connected Git account showing the Commit signing row](images/08-account-commit-signing-row.png)

### WHY IS THIS CHANGE NEEDED? IS IT OPTIONAL OR MANDATORY FOR THE USER?

Many organizations protect a repository by requiring every commit in it to be signed. Because Canvas produced unsigned commits, those repositories rejected every push from Canvas, and users could not work with them from Canvas. Commit signing makes those repositories accessible. A signed commit also gives a reviewer proof that the change came from the author named on it, rather than from anyone holding an access token for that Git account.

The change is optional, and Canvas behaves exactly as before if it is not used. The DevOps team chooses which Git providers have commit signing enabled, and a Git provider with commit signing disabled is unaffected. Each user then chooses whether to add a signing key while connecting a Git account, and can skip that step. Canvas continues to create unsigned commits until a signing key is added.

### HOW DOES A USER USE THIS FEATURE?

Two audiences are involved. The DevOps team enables commit signing for a Git provider when deploying Canvas. Every other user then configures their own signing key.

#### For the DevOps team: enabling commit signing for a Git provider

Add `commitSigningEnabled: true` to the Git provider entry in the `KIE_SANDBOX_AUTH_PROVIDERS` environment variable:

```json
{
  "id": "github_dot_com",
  "domain": "github.com",
  "type": "github",
  "group": "git",
  "commitSigningEnabled": true
}
```

#### For users: configuring your signing key

GnuPG must be installed to create a key. If you already have a PGP key that you use for signing commits elsewhere, proceed to step 3 and use that key.

1. Create a key pair. Enter the email address of your Git account when GnuPG requests one, because your Git provider matches the signature to your Git account by email.

   ```
   gpg --full-generate-key
   ```

2. Find your key ID.

   ```
   gpg --list-secret-keys --keyid-format=long
   ```

   Look for a line such as `sec ed25519/A1B2C3D4E5F60789`. Your key ID is only the part after the slash, which in this example is `A1B2C3D4E5F60789`. Use it in place of `<KEY_ID>` in the commands below.

3. Export your private key. Either print it to the terminal so that you can copy it:

   ```
   gpg --armor --export-secret-keys <KEY_ID>
   ```

   Or write it to a file, so that you can upload the file instead:

   ```
   gpg --armor --output myprivatekey.asc --export-secret-keys <KEY_ID>
   ```

4. In Canvas, open the accounts page and connect your Git account. Paste your access token as usual, then choose **Set up commit signing**.

   ![Step one of the connect wizard](images/01-wizard-authenticate.png)

5. Paste the private key from step 3 into the signing key text field, or select **Upload key file** and choose the file you saved.

   ![Step two of the wizard, before a key is added](images/02-signing-step-empty.png)

   The commands from steps 1 to 3 are also available within Canvas, under **How do I create a signing key?**

   ![The create a signing key instructions, expanded](images/03-create-key-instructions.png)

6. Review the key details that Canvas displays: the key ID, the identities and the expiry date. If your key has a passphrase, a passphrase field appears. Enter the passphrase, and select **Remember on this device** if you do not want to enter it again in later sessions.

   ![Key details shown after a key is added](images/04-signing-step-key-pasted.png)

   Canvas displays a warning at this point if any property of the key prevents your Git provider from marking your commits as "Verified".

   ![A warning about the key](images/05-key-warning.png)

7. Copy your public key using the copy button, then upload it to your Git provider. Canvas provides a direct link to the signing keys page of your Git provider.

   ![The public key, ready to copy](images/06-public-key-copy.png)

   To export the public key from a terminal instead, use either of these commands:

   ```
   gpg --armor --export <KEY_ID>
   ```

   ```
   gpg --armor --output mypublickey.asc --export <KEY_ID>
   ```

8. Select **Save**. Canvas signs every commit it creates on this Git account from this point onward.

9. In a later browser session, the first commit that requires your key opens a modal asking for your passphrase. This occurs once per session, and does not occur if you selected **Remember on this device** or your key has no passphrase.

   ![The Unlock your signing key modal](images/07-unlock-modal.png)

### WHAT DOES THIS CHANGE MEAN FOR THE NEW AND EXISTING USERS?

**For new users:** there is no mandatory setup step. Canvas behaves as before until you add a signing key.

**For existing users:** Git accounts you have already connected continue to work, and no action is required. Canvas stores connected Git accounts in your browser, and this change moves that stored format to a new version. Canvas migrates your existing Git accounts to the new version automatically the next time you open Canvas, without altering any of your data.

A Git account connected before this release has no signing key on it. Canvas cannot add a key to a Git account that is already connected, so to sign commits on that Git account, remove it from the accounts page and connect it again. The same applies to replacing or removing a key later. Removing a Git account does not affect the projects in your workspace.

### WHAT ARE THE RELEVANT USE CASES?

⚠️ None of the scenarios below has a dedicated documentation page today. The new section listed in the impact section above is where they belong.

- **Working with a repository that requires signed commits.** The repository rejects unsigned commits at push time, so the user cannot save any work from Canvas until commit signing is configured.
- **Meeting an organization policy that requires all commits to be signed.** Teams subject to an audit or compliance requirement need proof that each commit came from a named person.
- **Displaying "Verified" on a Git provider.** Reviewers can confirm that a commit came from its stated author and was not altered in transit.

### ADDITIONAL DETAILS WORTH NOTING

**Three conditions must all be met for a commit to display as "Verified".** Canvas signs the commit with the signing key. The user uploads the matching public key to the Git account. The commit's author email matches both a verified email on the Git account and an identity on the signing key. Canvas is responsible for the first condition only, and the user is responsible for the other two. A commit can be signed and pushed successfully and still display as "Unverified" if either of those two conditions is not met.

**PGP keys only.** Canvas connects to Git providers over HTTPS and does not support SSH, so SSH signing keys cannot be used.

**Canvas requires the private key, not the public key.** Pasting a public key is rejected with a message stating that a private key is required. The private key never leaves the browser.

**Problems that prevent a key from being saved.** Canvas displays these as an error message and keeps the Save button disabled, because a key with any of them cannot produce a signature. The key has been revoked, the key has expired, or the key has no signing capability. Any of these means the key is not a valid signing key, and the user must provide a different key.

**Problems that produce a warning only.** Canvas displays these as a warning message and still permits the key to be saved, because the key signs correctly and the push succeeds. What fails is the Git provider's ability to attribute the signature to the user, so the commit displays as "Unverified". The three cases are a key with no email address on it, a Git account with no email address on it, and a key whose email does not match the email of the Git account.

**Where the passphrase is stored.** By default Canvas retains the passphrase in memory for the current browser session only, and asks for it again in the next session. Selecting "Remember on this device" stores it in the browser instead, so Canvas no longer asks for it. This option is less secure, because anyone with access to that browser then has both the signing key and the passphrase that unlocks it.

**One key per Git account.** A user with several Git accounts connected configures commit signing for each Git account separately, and each Git account can use a different key.

---

## SUPPORTING REFERENCES

- **Design document:** [DBACLD-199727 - Signed Commits for Enhanced Security in BAMOE Canvas](https://github.ibm.com/dba/bamoe-design-docs/blob/main/DBACLD-199727%20-%20Signed%20Commits%20for%20Enhanced%20Security%20in%20BAMOE%20Canvas/README.md)
- **Pull Requests:**
  - Upstream, Apache KIE Tools: https://github.com/apache/incubator-kie-tools/pull/3690
  - Downstream, BAMOE Canvas: https://github.ibm.com/dba/bamoe/pull/1110
- **Jira / tracking issues:** [DBACLD-199727](https://jsw.ibm.com/browse/DBACLD-199727)
