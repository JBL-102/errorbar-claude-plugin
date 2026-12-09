# Errorbar

Statistics and graphs for lab data. This plugin gives your assistant two things:

- **The Errorbar statistics skill**, which has your assistant work the way a careful
  biostatistician would. It settles the study design first (what the experimental unit is,
  matched or independent groups, several measurements per animal or not). Then it chooses one
  primary test and writes down why, before any P value is seen. It checks assumptions as part of
  that plan, runs the test once, and reports the effect size with its confidence interval, the
  exact P value and n per group. Any further test is labelled exploratory.
- **The Errorbar connector**, which runs those analyses on Errorbar's engine in your own Errorbar
  projects: test recommendations from your table, assumption checks, results with a methods
  sentence, graphs and multi-panel figures, and R or Python scripts that reproduce them.

The skill works without the connector too: your assistant then follows the same steps with its
own reasoning or code.

## Install in Claude Code

Add this public plugin repository and install Errorbar:

```sh
claude plugin marketplace add JBL-102/errorbar-claude-plugin
claude plugin install errorbar@errorbar-claude-plugin
```

Then follow the [connection guide](https://telestarabio.com/errorbar/connect/) to sign in
with your Errorbar account. Claude directory approval is separate from installing this
repository in Claude Code.

## Use it

Ask in your own words, for example:

- "Which test should I use for this data?" with the data pasted or attached.
- "Analyse my weight-gain experiment in Errorbar and draw the graph."
- "Write the results paragraph and figure legend for this analysis."
- "Is the statistics in this draft right?"

Your assistant asks what the data cannot show (are the groups matched? is each value a different
animal?), tells you the test and the reason, then runs it.

To run analyses in Errorbar, connect the Errorbar connector and sign in with your Errorbar account
(a 14-day trial needs no card). At sign-in you choose which of your projects the connection may
use. Sign-up and the connection guide: <https://telestarabio.com/errorbar/connect/>.

## Data

The skill itself sends nothing anywhere. The connector sends the data and instructions you ask
your assistant to use to Errorbar's server at `https://telestarabio.com/errorbar/mcp`, which
saves them in your Errorbar account. Results, tables and graphs come back to your assistant. The
connector works only with projects you approved and never deletes projects. Do not use
patient-identifiable data.

Privacy policy: <https://telestarabio.com/errorbar/privacy/>. Terms:
<https://telestarabio.com/errorbar/terms/>. Help: <https://telestarabio.com/errorbar/connect/#help>.

Made by TenTwo Labs LLC. The skill and manifests are MIT licensed (see `LICENSE`); the Errorbar
app, its engine and its name and mark are not.
