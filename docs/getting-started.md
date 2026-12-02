# AGHub Getting Started

This guide takes you from the invitation email to your first working AGHub
login. In short, you will:

- join the AGHub collaboration in SRAM
- set up your AGHub/SURFcua password and 2FA
- create an SSH key and upload its public key
- log in and initialize your AGHub account

The steps can take a little time because several SURF systems synchronize in
the background. Once the account is set up, normal login is straightforward.

## Before You Begin

You need:

- the invitation email for the AGHub SRAM collaboration
- two AGHub account emails from SURFcua: one with your username and one with a password setup link
- an authenticator app that can create TOTP codes, such as privacyIDEA Authenticator, Google Authenticator, Microsoft Authenticator, or KeePassXC
- the computer (Windows, macOS, or Linux) from which you will connect to AGHub; Step 4 explains how to create an SSH key on it

!!! warning "Password setup link expires"

    The SURFcua password setup link is valid for 12 hours and can be used
    only once. Do not close the browser tab until the password setup has
    finished.

## Step 1: Join the SRAM Collaboration

SRAM manages whether your identity is a member of the AGHub collaboration.

1. Open the AGHub collaboration invitation email and accept the invitation.

    ![SRAM invitation page with the Login to accept the invite button](images/invite_accept.png)

2. Click **Login** and search for your identity provider.
3. Choose one login route:
    - **Preferred:** your institutional account, using the same institute email address that received the invitation.
    - **Fallback:** [EduID](https://eduid.nl/), if your institute is not available or institutional login cannot be enabled quickly.
4. Complete any 2FA step requested by your institute, SRAM, or EduID.

![Screen showing the institute search box](images/broad_select.png)

??? info "If your institute is not available in SRAM"

    If your institute appears but login fails with a message about SRAM not
    being activated, contact your local ICT or helpdesk. Include a screenshot
    of the error message and ask them to enable the institute Identity
    Provider for SURF Research Access Management. You can refer them to the
    [SRAM service provider information](https://dashboard.surfconext.nl/apps/8164/saml20_sp/about).

    If institutional login cannot be enabled quickly, use EduID as the
    fallback. Search for `eduid` in the identity provider box and select
    **eduID (NL)**. Other eduID services, such as those for Sweden or
    Switzerland, also appear in the list. If you do not already have an EduID
    account, create one first. EduID uses its own app-based 2FA during
    account setup.

    ![Identity provider search for eduid, with eduID (NL) in the list](images/eduid_select.png)

After you join the collaboration, you should receive AGHub/SURFcua onboarding
emails.

![Screen after joining SRAM collaboration](images/sram_joined.png)

!!! note "Synchronization can take ~20 minutes"

    Synchronization from SRAM to the AGHub account system can take about
    20 minutes. If you still cannot continue after one hour, contact an
    [AGHub administrator](index.md#getting-help).

## Step 2: Set Your AGHub Password

SURFcua is the SURF account portal used for AGHub login and SSH key
management. After your AGHub account is created, you receive two emails:

- `SURFcua new login <username> created` — contains your AGHub username and useful links.
- `SURFcua Update Your login` — contains the one-time password setup link.

Use the setup link from `SURFcua Update Your login`.

1. Open the password setup link and click **Click here to proceed**.
2. Enter a new password twice. Use at least 12 characters with lowercase, uppercase, number, and special character.
3. When the page says your account has been updated, click **Back to Application**.

This password is your AGHub/SURFcua portal password. You will use it when
logging in through the AGHub doornode and when adding or removing SSH keys in
the SURFcua portal.

## Step 3: Register 2FA for SURFcua

AGHub uses a TOTP token as the second factor for SURFcua login.

1. Log in at the [SURFcua portal](https://portal.cua.surf.nl/) with your AGHub username and the password you just set.
2. If the portal asks you to enroll a TOTP token, keep the QR-code page open.
3. Open your authenticator app on your phone or computer.
4. Add a new account (usually a `+`, **Add account**, or **Scan QR code** button) and choose to scan a QR code. Allow camera access if asked.
5. Point the camera at the QR code shown by SURFcua. The app creates a new entry and shows a 6-digit code that changes every ~30 seconds.
6. Type the current code into the SURFcua page and continue.
7. Accept the SURF CUA End Usage Agreement if prompted.

??? info "What if I cannot use a phone?"

    TOTP works the same way on a desktop. Install a desktop TOTP application
    such as KeePassXC and use its TOTP function instead of a phone app.
    Store any recovery information in a safe place.

    The AGHub/SURFcua 2FA is separate from any 2FA you may already use for
    your institute, SRAM, or EduID account.

SURF's reference page for this flow is
[SURFcua enrollment / 2FA](https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/62227385/SURFcua+enrollment+2FA).

## Step 4: Create and Upload Your SSH Key

AGHub login uses SSH key authentication. An SSH key comes as a pair of
files: a *private* key that stays on your computer, and a matching *public*
key that you upload once to SURFcua.

!!! danger "Never upload your private key"

    Only ever upload the *public* key (the file ending in `.pub`, or the
    text PuTTYgen shows as "Public key for pasting into OpenSSH
    authorized_keys file"). The private key must stay on your own computer.

Pick the tab that matches how you will connect. On Windows 10 and 11 we
recommend the **Windows (PowerShell)** route: nothing needs to be installed.
Use **Windows (PuTTY)** if you already use PuTTY or prefer a graphical program.
The tab you choose here is also selected in Step 5.

### 4a. Create a key pair (once per computer)

Skip this if you already have an SSH key you want to use.

=== "Windows (PowerShell)"

    1. Click the Windows **Start** button, type `PowerShell`, and open
       **Windows PowerShell** (or **Terminal**). A window with a text prompt
       such as `PS C:\Users\yourname>` appears.
    2. Type the following command and press ++enter++:

        ```powershell
        ssh-keygen -t ed25519
        ```

    3. When asked `Enter file in which to save the key`, just press ++enter++
       to accept the default location (`C:\Users\yourname\.ssh\id_ed25519`).
    4. When asked for a passphrase, type one (recommended) or press ++enter++
       for none, then repeat it. **Nothing appears on screen while you type
       — this is normal.**
    5. Copy the public key to the clipboard:

        ```powershell
        Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard
        ```

        To see it, run `Get-Content $HOME\.ssh\id_ed25519.pub`. It is one long
        line starting with `ssh-ed25519`.

    ??? info "`ssh-keygen` or `ssh` is not recognized"

        The OpenSSH client is part of Windows 10 (version 1809 and later) and
        Windows 11, but it can be switched off. Open **Settings → System →
        Optional features** (Windows 10: **Settings → Apps → Optional
        features**), click **View features / Add a feature**, search for
        **OpenSSH Client**, install it, and open a new PowerShell window.
        If this is not allowed on your managed computer, use the PuTTY route.

=== "Windows (PuTTY)"

    1. Download and install PuTTY from the
       [official PuTTY download page](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
       (the 64-bit `.msi` installer is usually right). This installs both
       **PuTTY** and **PuTTYgen**.
    2. Start **PuTTYgen** from the Start menu.
    3. At the bottom, under **Type of key to generate**, select **EdDSA**
       (Ed25519). RSA with 4096 bits also works.
    4. Click **Generate** and move your mouse over the empty area until the
       progress bar is full.
    5. Enter a **Key passphrase** (recommended) and repeat it under
       **Confirm passphrase**.
    6. Click **Save private key** and save it somewhere you will find again,
       for example `Documents\aghub.ppk`. You need this `.ppk` file in Step 5.
    7. Select **all** text in the box at the top labelled **Public key for
       pasting into OpenSSH authorized_keys file** and copy it
       (++ctrl+c++). It is one long line starting with `ssh-ed25519` (or
       `ssh-rsa`).

    !!! warning "Copy from the box, not from 'Save public key'"

        The file written by **Save public key** uses a different format that
        SURFcua does not accept. Always copy the text from the box at the top
        of the PuTTYgen window. You can get it again later by opening
        PuTTYgen, clicking **Load**, and selecting your `.ppk` file.

=== "macOS / Linux"

    1. Open a terminal (macOS: **Terminal** app).
    2. Create the key, press ++enter++ to accept the default file location,
       and optionally set a passphrase:

        ```bash
        ssh-keygen -t ed25519
        ```

    3. Show the public key and copy the whole line:

        ```bash
        cat ~/.ssh/id_ed25519.pub   # or id_rsa.pub for an older key
        ```

    More background: [Spider SSH key guide](https://spiderdocs.readthedocs.io/en/latest/Pages/ssh_keys.html).
    The SSH agent step there is optional for AGHub.

### 4b. Upload the public key to SURFcua

1. Open the [SURFcua portal](https://portal.cua.surf.nl/) and log in with your username, portal password, and 2FA code.
2. Go to **SSH Keys**.
3. Paste the full public key line you copied in 4a into the SSH key field.
4. Enter your AGHub/SURFcua portal password when the portal asks for confirmation.

    !!! warning "Which password to enter"

        The password requested when adding an SSH key is your AGHub/SURFcua
        portal password. It is *not* the optional passphrase that may protect
        your private SSH key on your own computer.

5. Click the button to add or upload the key.

??? info "Supported SSH key types and key removal"

    SURFcua supports common OpenSSH public key types: `ssh-ed25519`,
    `ssh-rsa`, ECDSA keys, and security-key based OpenSSH keys. You can
    remove old or unused keys from the same **SSH Keys** page.

SURF's reference page for profile and key management is
[SURFcua manage profile and ssh keys](https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/62227432/SURFcua+manage+profile+and+ssh+keys).

## Step 5: Log in to AGHub

After the account and SSH key have synchronized (this can take up to ~20
minutes), connect from the computer that holds your private SSH key.

You need your **AGHub username**. It is in the email
`SURFcua new login <username> created` and looks like
`sram-aghub-[first-initial][last-name]`, for example `sram-aghub-jdoe`.
In the examples below, replace `sram-aghub-jdoe` with your own username.

=== "Windows (PowerShell)"

    1. Open **Windows PowerShell** (or **Terminal**) from the Start menu, as in Step 4a.
    2. Type the following command, with your own username, and press ++enter++:

        ```powershell
        ssh sram-aghub-jdoe@doornode.hpcv.surf.nl
        ```

    3. The first time you connect, SSH asks
       `Are you sure you want to continue connecting (yes/no/[fingerprint])?`.
       Type `yes` and press ++enter++.
    4. If you set a passphrase on your key, type it and press ++enter++.
    5. Continue with the login prompts [below](#login-prompts).

=== "Windows (PuTTY)"

    1. Start **PuTTY** from the Start menu. The **Session** page opens.
    2. In **Host Name (or IP address)**, enter your username and the
       doornode, for example `sram-aghub-jdoe@doornode.hpcv.surf.nl`.
       Leave **Port** at `22` and **Connection type** at **SSH**.
    3. In the tree on the left, go to **Connection → SSH → Auth →
       Credentials** (older PuTTY versions: **Connection → SSH → Auth**).
    4. Next to **Private key file for authentication**, click **Browse...**
       and select the `.ppk` file you saved in Step 4a.
    5. Go back to **Session** in the tree. Under **Saved Sessions**, type a
       name such as `AGHub` and click **Save**. Next time you can just
       double-click `AGHub` in the list.
    6. Click **Open**.
    7. The first time you connect, PuTTY shows a **Security Alert** about the
       host key. Click **Accept**.
    8. If you set a passphrase on your key, type it and press ++enter++.
    9. Continue with the login prompts [below](#login-prompts).

    !!! tip "Copy and paste in PuTTY"

        Selecting text in the PuTTY window copies it automatically. Right-click
        in the PuTTY window to paste. ++ctrl+v++ does **not** paste in PuTTY.

=== "macOS / Linux"

    1. Open a terminal.
    2. Run, with your own username:

        ```bash
        ssh sram-aghub-jdoe@doornode.hpcv.surf.nl
        ```

    3. The first time you connect, type `yes` to accept the host key.
    4. If you set a passphrase on your key, type it.
    5. Continue with the login prompts [below](#login-prompts).

### Login prompts { #login-prompts }

The doornode then asks for:

1. **Environment:** select `aghub` from the list.
2. **Password:** your AGHub/SURFcua portal password (from Step 2).
3. **Code:** the current 6-digit code from your authenticator app (from Step 3).

!!! note "Nothing appears while typing passwords"

    When you type a password or passphrase, no characters or dots are shown.
    This is normal for SSH. Type it and press ++enter++.

If login succeeds, you will see the AGHub banner.

## Step 6: Initialize Your AGHub Account

Run the initialization script once:

```bash
/project/aghub/Share/init/init.sh
```

The script sets up:

- a default Conda environment in your home directory
- `~/rd`, used later for mounting Research Drive
- useful scripts in `~/bin`, including Research Drive mount helpers
- default shell, editor, and screen configuration files

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Password setup link expired | Ask an [AGHub administrator](index.md#getting-help) or SURF support for a new SURFcua update link. |
| Authenticator code is rejected | Wait for the next code and try again. Check that your phone or computer clock is set automatically. |
| SSH login still fails after upload | Wait for synchronization. Confirm you uploaded the public key, not the private key. If it still fails after ~1 hour, contact an [AGHub administrator](index.md#getting-help). |
| `Permission denied (publickey)` | The key on your computer does not match the uploaded key, or synchronization is not finished. In PuTTY, check that the `.ppk` file is selected under **Connection → SSH → Auth → Credentials**. |
| Windows: `ssh` is not recognized | Install the **OpenSSH Client** optional feature (see Step 4a), or use PuTTY. |
| PuTTY: `No supported authentication methods available` | No private key was selected, or the session was not saved with it. Load the saved session, select the `.ppk` file again, click **Save**, then **Open**. |
| Institute login is unavailable in SRAM | Use EduID as a temporary route, or ask your institute helpdesk to enable SRAM access. |

## Next Steps

1. Configure data transfer: [Use of Research Drive](research-drive.md)
2. Install extra tools if needed: [Installation of Software Packages](installing-software.md)
3. Submit your first jobs: [Spider SLURM Getting Started](https://spiderdocs.readthedocs.io/en/latest/Pages/getting_started.html)
