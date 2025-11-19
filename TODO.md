# Deployment to Netlify TODO

- [x] Create requirements.txt with dependencies (Flask, pandas, numpy, scikit-learn) in netlify/functions/
- [x] Create public/index.html by copying templates/index.html and updating fetch URL to /.netlify/functions/predict
- [x] Create netlify/functions/predict.py as serverless function replicating predict logic
- [x] Create netlify.toml for Netlify configuration
- [x] Install Netlify CLI if not present
- [x] Run netlify deploy to deploy the project
- [ ] Test the deployed site
