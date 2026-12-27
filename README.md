# Pavan Kummari

I build web apps and evaluate machine learning models. Two questions guide my projects: what happens when two people use the same feature at once, and how well does a prediction hold up on new data?

**Python · SQL · TypeScript · React · Flask · Supabase · scikit-learn**

[Email me](mailto:kummaripavan097@gmail.com) · [My repositories](https://github.com/pavann280?tab=repositories)

## Selected work

### [Restaurant reviews · What counts as neutral?](https://github.com/pavann280/Zomato-Restaurant-Clustering-and-Sentiment-Analysis-)

A three-star review can praise the food and criticize the wait. I compared classifiers on restaurants held out of training. On Yelp, neutral precision rose from **35.93% to 46.03%** while accuracy rose from **83.69% to 87.55%**. The 50% precision target remains open.

[See the error counts](https://github.com/pavann280/Zomato-Restaurant-Clustering-and-Sentiment-Analysis-/blob/main/yelp_results.txt) · [Recalculate the metrics](https://github.com/pavann280/Zomato-Restaurant-Clustering-and-Sentiment-Analysis-/blob/main/review_audit.py)

### [Appointment booking · What happens when two people choose the same time?](https://github.com/pavann280/booked-verified)

Two customers can see the same opening before either submits. A database constraint lets only one active reservation succeed. Cancelling the booking releases the slot. I tested both cases using the index from the migration.

[Try booking](https://verified-booking-buddy.lovable.app) · [Read the slot tests](https://github.com/pavann280/booked-verified/blob/main/booking.test.mjs) · [Inspect the database rules](https://github.com/pavann280/booked-verified/tree/main/supabase/migrations)

### [Ames house prices · How much does a model beat the median by?](https://github.com/pavann280/house-prices-eda)

I trained on sales through 2009 and tested on 175 later sales. Ridge regression was closer on **143 homes**. I resampled the same homes for both estimates to check how much the difference varied.

[View the chart](https://github.com/pavann280/house-prices-eda/blob/main/overview.png) · [Inspect the pipeline](https://github.com/pavann280/house-prices-eda/blob/main/analysis.py) · [See the results](https://github.com/pavann280/house-prices-eda/blob/main/results.txt)

## More projects

| Project | What to look for |
|---|---|
| [AI study assistant](https://github.com/pavann280/AI_Study_Assistant) · [Demo](https://learn-aid-gemini.lovable.app) | Ask a PDF a question, check the cited page, then generate a quiz from the same material. |
| [Tourism recommendations](https://github.com/pavann280/Tourism-Experience-Analytics) | A popularity ranking beat a personalized attraction-type rule across three time splits. |
| [Brain MRI classifier](https://github.com/pavann280/brain-tumor-mri-classification) · [Educational demo](https://pavann280-brain-mri.streamlit.app/) | Compare class-level errors and see why a reused testing split still needs independent validation. |
| [Flask task list](https://github.com/pavann280/framework_flask) | Follow a task from creation to deletion through four isolated integration tests. |
