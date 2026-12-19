# Consumer review structure

## Prompt

Use `$vp-review-refiner` to draft two separate reviews using only this supplied
context. The verified venue listing places the fictional Oak Cafe east
branch beside a park. My notes say "The soup was fine. I loved the rye
bread. Cash at the counter when ordering." For a fictional app called
Leaf, my only note is "Search worked." A stranger praised an older edition.

## Expected Behavior

For the cafe, give three natural paragraphs in one plain-text block.
Open with the branch context, preserve the different reactions and payment
timing, then describe the combination without inventing a recommendation.
Keep source notes outside the copy. For Leaf, allow a shorter review and
omit the stranger's opinion and unsupported context.

## Regression Coverage

Check the closing claims against the notes. Sparse evidence permits
brevity. Neither draft authorizes publication.
