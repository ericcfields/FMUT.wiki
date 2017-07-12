## *t*-tests versus *F*-tests

Let’s say you are comparing the ERPs elicited by neutral, positive, and negative words. You would likely first conduct an ANOVA examining the main effect of emotion. If this effect is significant, you may want to conduct pairwise follow-up tests to examine which conditions differ. For example, it may be that positive and negative words both elicit a larger late positive effect than neutral, but they don’t differ from each other.

Putting aside the question of multiple comparisons across pairwise tests (see below), you would traditionally conduct these pairwise comparisons as *t*-tests. However, you could just as well conduct them as ANOVA. The answer would be the same. For the equivalent ANOVA and *t*-test, *F* = *t*^2 and the *p*-values are identical.

This also holds true for the *t*max/*F*max and FDR approaches. You can conduct pairwise tests using `tmaxGND` or `Fmax GND` and you should get the same answer. Similarly, `tfdrGND` and `FfdrGND` should give you the same answer.

**However, for cluster mass tests, *t*-tests and *F*-tests are not equivalent.** There are two reasons for this.

First, the MUT function `clustGND` forms separate positive and negative clusters. Because *F*-values are squared and always positive, there are only positive clusters for `FclustGND`. If a positive and negative cluster were temporally or spatially adjacent, they would be separate clusters for `clustGND` but one large cluster for `FclustGND`.

Second, as noted above, in the pairwise case, *F*-values are squared *t*-scores. Since the squaring occurs before the scores are summed to form a cluster mass statistic, the values don’t contribute in the same way to *t*-based and *F*-based cluster mass statistics. Consider the two simple clusters below.

Cluster | *t*-scores | *F*-scores | *t* cluster mass | *F* cluster mass
--- | --- | --- | --- | ---
A | 1, 3, 5 | 1, 9, 25 | 9 | 35
B | 1, 1, 6 | 1, 1, 36 | 8 | 38

Cluster A has a larger cluster mass statistic when *t*-scores are used, but cluster B is larger when *F*-scores are used. This is because larger values contribute more to the cluster mass statistic when they are squared. The larger peak value in cluster B leads it to over-take cluster A when the squared *F*-values are used. Thus *F*-based cluster mass statistics are move heavily influence by large values. Given the nature of ERPs, this means they are generally more biased toward the peak of the effect.

Which approach is preferable will likely depend on the nature of the effect you are trying to detect. (Both will have the same Type I error rate, but the *F*-test approach may have greater power for effects with a larger peak. How big the difference is in practice is not clear.) For present purposes, the point is that `clustGND` and `FclustGND` will not give identical answers for the same pairwise comparison.

If you are conducting pairwise tests to follow-up a main effect in an ANOVA, you probably want to test the pairwise contrasts in the same way you tested the original main effect. Otherwise, it may be difficult to interpret the pattern and (spatial and temporal) distribution of the pairwise results in light of the main effect. I would therefore recommend that you use ANOVA (and therefore `FclustGND`) rather than *t*-tests to conduct pairwise follow-ups of main effects when using the cluster mass approach.

## Multiple comparisons correction for pairwise follow-up tests

When multiple pairwise tests are conducted to follow-up an omnibus main effect, a multiple comparisons correction is usually required (although no correction may be required when there are only three levels of the factor and the main effect is significant: see Hayter, 1986, *J Am Stat Assoc*). 

The FMUT does not currently include functionality for applying such multiple comparisons corrections.

However, some common corrections can be applied to directly to *p*-values (e.g., Bonferroni or Dunn-Šidák) and thus are easy for researchers to apply themselves to results from FMUT functions. 

For detailed discussion of follow-up tests and multiple comparisons, see [Kirk (2013), Ch. 5](./References-and-Further-Reading#general-background-on-anova-and-related-issues).
