1. Send pull request
1. Review pull request and finalize code
1. Review the Vercel staging deployment according to [these steps](#review-deployment)
1. Squash and merge pull request
1. Once Vercel has deployed the code to production, review the production deployment according to [these steps](#review-deployment)

## Review deployment

1. Check the different types of pages:
    * Full page: `/alyson-hannigan`
    * Incomplete page: `/martin-freeman`
    * Contribute intro page: `~/contribute?name=Alyson+Hannigan&slug=alyson-hannigan`
1. For each page, use Chrome mobile view and desktop view to do the following:
    1. Inspect the UI visually, make sure there's nothing weird going on
    1. play around and use any interactive elements, like search
    1. Run Google Lighthouse

    If you find any bugs or issues, push fixes and re-review pull request. Then re-do the steps above.
