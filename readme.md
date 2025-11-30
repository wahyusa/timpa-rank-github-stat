<img src="https://github-stat-pi-sepia.vercel.app/api?username=wahyusa&show_icons=true" />

# Timpa Rank GitHub Stat

This is a **fork** from [github-readme-stats](https://github.com/anuraghazra/github-readme-stats), intended to show a custom rank on top of the original rank, famously known as "timpa" in Indonesia.

## How This Works

I simply **added** a new SVG mask pattern and **used** it, **then added** a new CSS class and different colors... **voilà**, it works!

The original source file is [stats.js](https://github.com/anuraghazra/github-readme-stats/blob/master/src/cards/stats.js).

This repository only changes that one file related to card SVG rendering to implement this new **SS rank**.

For **those** who want to have a little achievement in their meaningless life... or average sad life, **bro**, at least you can have this SS rank for yourself. Stay alive and be a strong human.

## Usage

Just do `img src` or markdown image as usual

```markdown
<img src="https://your-penimpa-url.vercel.app/api?username=wahyusa&show_icons=true" />
```

**You should install this yourself... don't use my URL LOL.**

The fastest way is to deploy to Vercel, using your GitHub token as an environment variable.

The default environment key is `PAT_1` with the value your GitHub Token.

(the Vercel URL will prompt you to insert the GitHub token).

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fwahyusa%2Ftimpa-rank-github-stat&env=PAT-1&envDescription=Required%20to%20fetch%20your%20GitHub%20Stats.&envLink=https%3A%2F%2Fgithub.com%2Fanuraghazra%2Fgithub-readme-stats%3Ftab%3Dreadme-ov-file%23deploy-on-your-own&project-name=timpa-rank-stats&repository-name=timpa-rank-github-stat)

**Alternatively,** you can deploy on your preferred service like Cloudflare etc by

[Following this official guide](https://github.com/anuraghazra/github-readme-stats?tab=readme-ov-file#deploy-on-your-own)

## Configuration

IDK. You can follow the [PDF file guide](https://github.com/wahyusa/timpa-rank-github-stat/blob/main/TUTOR.pdf)

it points out exactly which lines should be changed or added if you want to modify the colors, etc.

I plan to make this easier to configure, but the original repo itself doesn't offer that option, so I **don't want to (I'm lazy)**.

## Credits

Again, this is just a fork for **fun purposes**. Respect the original creator by giving **them** stars and support, not this repo, LOL.

But if you like this repo, then it's up to you to give stars or contribute that configurable system we talked about **above**.

### Fun fact

I am editing all this script in browser with GitHub UI 💀

.
