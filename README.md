# AI Book Price Tracker BD

বাংলাদেশের বইয়ের দোকান থেকে বইয়ের দাম যাচাই করার অটোমেশন। Rokomari, Wafilife ও BoiBazar-এর দাম তুলনা করে সবচেয়ে কম দাম খুঁজে বের করে।

## কীভাবে কাজ করে

1. Google Sheet-এর Books তালিকা থেকে `active = TRUE` বইগুলো পড়া হয়
2. প্রতিটা বইয়ের দোকানের পাতা থেকে আসল দাম সংগ্রহ করা হয়
3. Gemini AI দামের অবস্থা যাচাই করে: `good_deal`, `price_drop`, `price_increase` বা `no_change`
4. ফলাফল Price History-তে জমা হয়
5. টেবিল আকারে ইমেইলে রিপোর্ট পাঠানো হয়

## ফাইল

- `book-price-tracker-workflow.json` — n8n workflow, n8n-এ Import করে চালানো যাবে

## ব্যবহার

n8n-এ workflow ফাইলটা Import করো, তারপর নিজের Google Sheet ও Gmail credential বসিয়ে Execute করো। কোন বই যাচাই হবে তা Sheet-এর Books তালিকায় `active` ঘরে TRUE/FALSE দিয়ে ঠিক করা যায়।
