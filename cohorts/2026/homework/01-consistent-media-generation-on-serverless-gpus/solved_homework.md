## Homework 1: GPU Media Worker

> [!NOTE]
> You need a Nebius project with credits. See [Module 1](../../../../01-consistent-media-generation-on-serverless-gpus/README.md).
> Stop or delete every Endpoint, Job and DevLab when you're done. A forgotten Endpoint bills while it's RUNNING.

```
Edited the Markdown for easy reference while filling up the form.
```


### Generate and measure

1. Turn your idea into a prompt.
2. Generate **10 assets in one run**: one startup, one model load, ten generations. Use the same prompt, or ten variations of your idea.
3. Save the assets. Then stop the Endpoint, or delete the DevLab.
4. Record the startup, the model load and the time for each asset. Split them into the fixed cost per run and the cost per asset, as lesson 05 does.
5. Use the price per hour your run paid: the preemptible price for your GPU and region at the time of the run, or the regular price on a DevLab. See [Nebius prices](https://nebius.com/prices).
6. Project the cost per asset to N = 1000 from your run.

### Question 1

What is the creative idea behind your asset? Why did you choose this topic? Two or three sentences.

Creating Happy new Year 2027 greeting cards with tom-n-jerry themed with specific background from each country.

Chose it because this is variation of the topic mentioned in the ocurse with specific changes to each user like the country. This allows me to apply the concepts by not deviating from the app we are building and focus more on understanding the nebius platform.


### Question 2

Which model did you use?

Sana Model (from the batch inference code)

### Question 3

Which modality?

- Image <-
- Video
- Speech
- Music
- Other

### Question 4

How did you run it?

- Endpoint
- DevLab <-
- Job

### Question 5

Which GPU did you run on?

- L40S
- H100 <-
- H200
- RTX PRO 6000
- Other

### Question 6

What was your median generation time per media asset, in seconds?

0.8 s
### Question 7

What is your projected cost per asset at N = 1000, in USD?
1.47$

## Learning in Public

Share your asset and the idea behind it in a short post. Tag DataTalksClub and Nebius, and submit the post link with your homework. Don't share credentials, Endpoint tokens or bucket keys.

See the [learning in public guide](https://datatalks.club/docs/courses/zoomcamp-logistics/learning-in-public/) for more ideas.

### Example post for LinkedIn

```text
Completed Module 1 of Production AI Agents for Generative Media!

I ran Efficient-Large-Model/Sana_1600M_1024px_diffusers on Nebius Serverless AI and generated this image (attached one of the few).
It takes 0.8s s to generate one asset (median of 10) on the Devlab Serverless AI.
At 1000 assets, one costs about $1.47***.
[
    *** 1000 assets are not generated, cost per card is projected to 1000 cards. Based on what we use (like Endpoint/Devlab/Job for accesing the models) it may defer. 
    For the whole experiment on DevLab , start to finish, I was charged around 7.84$( Subtotal=6.64$ + VAT=1.20$ ). This was because I used the Devlab which is priced as regular price ( $4.5/hour ). I think this cost could have been decreased a lot by using the endpoint channel to access the models. This is because my use case doesn't use heavy image+text-2-Video generation or text-2-audio generation all in one. So using a standalone devlab for the same is not economical.
]

The idea: I wanted to create the Happy New Year 2027 greeting cards with the faded background based on the user's country of origin. This gave me an idea about how to use the @Nebius's AI CLoud platform, use various channels(Endpoint, Devlab, Job) to access platform. And calculating the cost per card and projecting it producing 1000 cards. The projects cost provides a rough estimates before paying the service upfrount and allows to have an ballpark estimation of how much should it would cost for my use-case before hand. 

Improvements:
>The flags are not faded.
>The images are distorted.
>The text in the image is distorted.

My code and assets generated: [Link](https://github.com/MekongDelta-mind/production-ai-agents-for-media-generation/tree/hw1/cohorts/2026/homework/01-consistent-media-generation-on-serverless-gpus)

@DataTalksClub @Nebius 
```

## Submit the results

* Submit your results here: https://courses.datatalks.club/production-ai-agents-generative-media/homework/module1
* All questions are about your own run. Any honest answer counts.

## Clean up

> [!WARNING]
> 🧹 **Remove all running resources when you're done, even after a failed run.** Stop or delete every Endpoint, Job and DevLab you started. An Endpoint or DevLab keeps billing while it runs, even when idle, and a stopped DevLab still bills its disk until you delete it. Delete bucket data you no longer need. Check **Billing → Usage** the next day to confirm nothing is still billing.
