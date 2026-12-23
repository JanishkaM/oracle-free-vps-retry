# Oracle Free VPS Retry

Automatically retry Oracle Cloud Free Tier VPS provisioning when Oracle reports that host capacity is unavailable.

The workflow uses GitHub Actions and Oracle Cloud Resource Manager.

## 1. How does this work?

Imagine:

- Oracle Cloud is a shop.
- Your VPS is the product you want.
- The shop sometimes says: "Sorry, no stock."
- GitHub is your assistant.
- GitHub keeps checking whether stock is available.

When Oracle has capacity, GitHub submits the provisioning job.

You don't need to sit in front of your computer.

### Workflow process

1. GitHub starts the workflow every two hours.
2. GitHub checks whether a VPS success notification already exists.
3. GitHub connects to Oracle Cloud.
4. GitHub checks your Resource Manager stack.
5. GitHub checks previous provisioning jobs.
6. If a job is running, it waits.
7. If the previous job failed because of insufficient capacity, it retries.
8. If the stack has no previous Apply job, it starts the initial Apply.
9. If the Apply succeeds, GitHub creates a success notification issue.
10. You receive a notification and can connect to your VPS.

**Important:** This workflow uses an existing Resource Manager stack. It does not create a new stack every time it runs.

## 2. Requirements

You need:

- An Oracle Cloud account.
- An Oracle Resource Manager stack containing your VPS Terraform configuration.
- An Oracle API signing key.
- An Oracle IAM policy allowing the required Resource Manager and compute operations.
- A GitHub repository.
- GitHub Actions enabled.

## 3. GitHub Secrets

Navigate to:

Repository → Settings → Secrets and variables → Actions → Repository secrets.

Create these six secrets:

| Secret | Description |
|---|---|
| OCI_USER_OCID | Oracle user OCID |
| OCI_TENANCY_OCID | Oracle tenancy OCID |
| OCI_FINGERPRINT | API signing key fingerprint |
| OCI_PRIVATE_KEY | API signing private key |
| OCI_REGION | Oracle region |
| OCI_STACK_OCID | Resource Manager stack OCID |

### OCI_USER_OCID

Open Oracle Cloud Console.

1. Click your profile icon.
2. Open My Profile or User Settings.
3. Copy your User OCID.

### OCI_TENANCY_OCID

1. Click your profile icon.
2. Open your tenancy details.
3. Copy the Tenancy OCID.

### OCI_FINGERPRINT and OCI_PRIVATE_KEY

1. Open your Oracle User Settings.
2. Navigate to API Keys.
3. Click Add API Key.
4. Select Generate API Key Pair.
5. Download the private key.
6. Add the key.
7. Copy the fingerprint displayed by Oracle.
8. Open the downloaded PEM file.
9. Copy its entire contents into the GitHub secret OCI_PRIVATE_KEY.

Do not upload your SSH private key here.

The API signing key and SSH key are different.

The workflow currently expects an unencrypted API private key.

### OCI_REGION

For India West (Mumbai), use:

`ap-mumbai-1`

### OCI_STACK_OCID

1. Open Oracle Cloud Console.
2. Search for Resource Manager.
3. Open Stacks.
4. Select your VPS stack.
5. Copy its OCID.

Make sure the stack belongs to the Mumbai region.

## 4. Optional GitHub Variable

Navigate to:

Settings → Secrets and variables → Actions → Variables.

Create:

| Name | Value |
|---|---|
| GH_NOTIFY_USER | Your GitHub username |

This variable is optional.

It allows the success notification to mention your GitHub account.

Do not include the @ symbol.

## 5. SSH key configuration

Your SSH key is separate from the API key.

Your VPS Terraform configuration must use your SSH public key so that you can connect after provisioning.

For example, the Terraform instance configuration should receive your public key through its SSH public key input.

The workflow does not need your SSH private key.

Keep your private SSH key safely on your Mac.

## 6. Workflow schedule

The workflow uses:

`17 */2 * * *`

This means:

- Every two hours.
- At minute 17.
- In UTC.

For Sri Lanka time, the approximate scheduled times are:

- 05:47
- 07:47
- 09:47
- 11:47
- 13:47
- 15:47
- 17:47
- 19:47
- 21:47
- 23:47
- 01:47
- 03:47

GitHub scheduled workflows can occasionally start later than their scheduled time.

You can also start the workflow manually using the Run workflow button.

## 7. How to test

1. Open your GitHub repository.
2. Click Actions.
3. Select Oracle Free VPS Retry.
4. Click Run workflow.
5. Select the default branch.
6. Click Run workflow.

Check the logs.

A successful connection to Oracle should show:

- Stack access verified.
- Jobs found.
- Active jobs.
- Latest Apply state.

If Oracle has no previous Apply job, the workflow submits the initial Apply.

If Oracle reports insufficient host capacity, the workflow waits until its next scheduled run and tries again.

If a failure is unrelated to capacity, the workflow stops and requests manual investigation.

## 8. How to know when you get the VPS

When the latest Apply job reaches SUCCEEDED:

1. GitHub detects the successful Apply.
2. GitHub creates a GitHub Issue titled Oracle VPS Provisioned.
3. You receive a notification.
4. Open Oracle Cloud Console.
5. Navigate to Compute → Instances.
6. Find your instance.
7. Check that its state is RUNNING.
8. Copy its public IPv4 address.

## 9. Connect to your VPS

Open Terminal on your Mac.

Set your SSH private key permissions:

`chmod 600 /path/to/oracle_vps`

Connect:

`ssh -i /path/to/oracle_vps ubuntu@YOUR_PUBLIC_IP`

Replace YOUR_PUBLIC_IP with the actual public IP address.

## 10. Stop the workflow after success

Once you have your VPS:

1. Open GitHub Actions.
2. Select Oracle Free VPS Retry.
3. Open the three-dot menu.
4. Disable the workflow.

This prevents unnecessary future Oracle API requests and provisioning attempts.

## 11. Security rules

- Never commit API private keys to GitHub.
- Never commit SSH private keys.
- Never share your Oracle private key publicly.
- Store credentials only in GitHub Secrets.
- Keep your SSH private key on your own computer.
- Do not expose unnecessary VPS ports.
- Keep your Oracle IAM policies limited to the operations required.

## 12. Troubleshooting

| Error | What to check |
|---|---|
| NotAuthorizedOrNotFound | API key, OCIDs and IAM policies |
| Invalid authentication | Fingerprint and private key |
| Stack access failed | Stack OCID and region |
| Out of host capacity | Wait for the next retry |
| Non-capacity failure | Inspect Oracle job logs |
| Unexpected Oracle jobs response | Check the OCI CLI response format |
| GitHub issue creation failed | Check Actions issue-write permissions |

## 13. Important notes

- This workflow does not guarantee that Oracle will provide a VPS.
- Oracle capacity availability is controlled by Oracle.
- The workflow retries the same Resource Manager stack.
- It does not automatically create a new stack.
- It does not generate SSH keys.
- It does not automatically configure your VPS after provisioning.
- It only creates a success notification after a successful Apply.

**Goal:** Set it up once, let GitHub check Oracle automatically, and receive a notification when your VPS is provisioned.
