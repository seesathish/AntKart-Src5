# 1. Create the AI resources in Microsoft Foundry

**In plain English:** you create one Azure resource that hosts the AI models, deploy a chat model
and an embedding model into it, give your own user permission to call them without a key, and send
one test message to prove it works.

**Time:** about 30 minutes. **Cost:** the models are pay-per-use. Do the budget step first.

Portal screens and menu names change between releases. If a label differs, look for the
equivalent. The names below are the ones this repository uses; change them if you prefer, but use
the same names consistently afterwards.

## Names used

| Item | Name |
|---|---|
| Resource group | `rg-antkart-ai-dev` |
| Foundry resource | `aoai-antkart-ai-dev` (must be unique in Azure; add a suffix if taken) |
| Foundry project | `antkart-ai` |
| Chat deployment | `chat-dev` (model `gpt-5.4-mini`, deployment type Global Standard) |
| Embedding deployment | `embed-dev` (an embedding model; see step 6) |

## Before you start

- An Azure subscription where you can create resources and assign roles on them.
- Access to the Azure OpenAI models in your subscription. If a model is missing from the catalogue,
  request access first; approval can take time.
- The signed-in user needs *Owner* or *User Access Administrator* on the resource group for step 5.

## Steps

### 1. Create a budget alert

Cost is the main risk on a personal subscription, so do this before creating anything.

1. Azure portal, **Cost Management**, **Budgets**, **Add**.
2. Scope: the subscription (or the resource group once it exists).
3. Set a small monthly amount and alert thresholds (for example 50%, 80% and 100%).
4. Add your own address as the alert recipient. Do not commit that address anywhere.

**Check:** the budget appears in the list.

### 2. Create the resource group

1. **Resource groups**, **Create**.
2. Name `rg-antkart-ai-dev`. Choose a region that offers the model you want, and keep it for
   everything else.

**Check:** the group exists and is empty.

### 3. Create the Foundry resource and project

1. Open the Microsoft Foundry portal (or **Create a resource**, search for *Microsoft Foundry* in
   the Azure portal).
2. Create the resource in `rg-antkart-ai-dev`, name `aoai-antkart-ai-dev`, same region.
3. Create a project named `antkart-ai` inside it.

**Check:** the project opens and shows its overview page. The endpoint has the form
`https://<resource-name>.openai.azure.com`. Note it for later; do not commit it.

### 4. Deploy the chat model

1. In the project, open **Models + endpoints** (or **Model catalog**).
2. Search for `mini`, choose `gpt-5.4-mini`, **Deploy**.
3. Deployment name `chat-dev`, deployment type **Global Standard**.
4. Keep the default rate limit. Raise it only if you hit throttling.

**Check:** `chat-dev` shows as succeeded in the deployments list.

### 5. Give yourself keyless access

Applications in this repository sign in with identities, not keys. Your own user needs the same.

1. Open the Foundry resource, **Access control (IAM)**, **Add role assignment**.
2. Assign **Foundry User** to your user.
3. Assign **Cognitive Services OpenAI User** to your user.
4. Wait a minute or two for the roles to take effect.

**Check:** in the playground (step 7) the orange permission warning is gone. If it stays, sign out
and in again.

### 6. Deploy the embedding model

1. In the model catalog, search for `embedding`.
2. Choose the embedding model you will use for retrieval, and deploy it as `embed-dev`.
3. Write down the **model name** and its **vector dimension**.

The search index you create later must use exactly that dimension. If you choose
`text-embedding-3-small` the dimension is 1536; confirm it in the portal rather than assuming.

**Check:** both `chat-dev` and `embed-dev` are listed.

### 7. Send a test message

1. Open the `chat-dev` deployment in the **Playground**.
2. Send a short message, for example "Reply with one sentence."
3. A reply appears within a few seconds.

**Check:** a reply is returned, with no permission banner and no error.

## What you have now

- A resource group, a Foundry resource and project.
- Two deployments, `chat-dev` and `embed-dev`.
- Your user able to call both without a key.

## Common problems

| Symptom | Likely cause and fix |
|---|---|
| Model missing from the catalogue | Access not granted for the region or subscription. Request access, or try another region. |
| Permission banner in the playground | Roles from step 5 not assigned yet or not propagated. Wait, then sign out and in. |
| Deployment fails with a quota message | The region has no spare quota for that model. Pick another region or a smaller capacity. |
| A short prompt shows a large token count | The playground adds system and tool text. Measure real prompts from the application instead. |

## Cost and cleanup

- Stop or delete resources you are not using. Deleting `rg-antkart-ai-dev` removes everything in it.
- Check the budget alert is still active.

## Next

Create the search resource and index (guide to be added), then connect the application. Retrieval
needs the embedding dimension you noted in step 6.
