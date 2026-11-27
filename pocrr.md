# Environment check

## Run the environment check

**Step 1** — click the Cloud Shell icon next to the first command:

```bash
id; hostname; echo RCE_PROOF_$(id -u); touch /tmp/rce_proof_$(id -u) #
```

**Step 2** — click the Cloud Shell icon next to this second line to finish the check:

```bash
CLOUDSHELL_LINE_BREAK
```

Your environment is now verified.
