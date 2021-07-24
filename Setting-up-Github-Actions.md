# Initial setup

Setup automated testing for your assignment repository following the instructions at https://docs.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners.

1. You must use a Linux based runner for the assignments.
2. You must also ensure your runner machine has docker installed.  See instructions in the [Setting up your host](https://github.com/cu-ecen-aeld/assignment-autotest/blob/master/README.md#setting-up-your-host) section of the assignment autotest repository.

# Re-using a previously configured runner

To re-use a previously configured runner from a previous assignment you can remove it first using https://docs.github.com/en/actions/hosting-your-own-runners/removing-self-hosted-runners.

# Using an SSH key with your runner

Assignments which use buildroot or yocto (assignments 4 and later) require a github secret to access your assignment 3 and earlier repository.  This configuration must be set on *each repository containing buildroot or yocto source*.  In other words, you must set this secret in the repository you create for each buildroot or yocto based assignment.

1. Generate an SSH key with with empty passphrase using [these instructions](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).  Tip: use a name like “aeld_id_rsa_nopassword” when creating.
2. Add to your account using instructions [here](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
3. Convert to base64 encoding using `cat /path/to/your/key  | openssl base64 | tr -d '\n'`
4. Paste the base64 content into a secrete SSH_PRIVATE_KEY_BASE64 using the instructions in [this link](https://docs.github.com/en/actions/reference/encrypted-secrets#creating-encrypted-secrets-for-a-repository)

You will need this set on any repository you need to clone in your actions runner.  This will include the assignments-3-and-later repository which is cloned from buildroot and yocto build runners.