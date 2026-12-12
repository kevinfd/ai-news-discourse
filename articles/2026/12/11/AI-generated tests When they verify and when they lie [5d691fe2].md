---
id: "5d691fe2f0b3888e"
title: "AI-generated tests: When they verify and when they lie"
url: "https://thenewstack.io/ai-generated-tests-false-passes"
link: "https://thenewstack.io/ai-generated-tests-false-passes"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-11T15:30:00Z"
published_date: "2026-12-11"
collected_at: "2026-12-12T13:04:23Z"
authors: ["Bhawana Kumari"]
language: "en"
summary: "A failing test is annoying. A passing test that should have failed is worse because no one is expecting it. \n\n We hit this while building an application for a client. Our AI-generated tests passed , and the application was broken. The tests weren’t flaky or misconfigured. They ran, they asserted, and they passed. They just asserted the wrong things, so silent regressions slipped through and…"
tags: ["AI Agents", "AI Engineering", "Software Testing", "sponsor-testmu-ai", "sponsored-post-contributed"]
orgs: []
topics: ["agents & coding", "search & media", "products & launches"]
content_source: "summary"
word_count: 1764
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# AI-generated tests: When they verify and when they lie

The New Stack · Bhawana Kumari · 2026-12-11

A failing test is annoying. A passing test that should have failed is worse because no one is expecting it. 

 We hit this while building an application for a client. Our AI-generated tests passed , and the application was broken. The tests weren’t flaky or misconfigured. They ran, they asserted, and they passed. They just asserted the wrong things, so silent regressions slipped through and piled up behind a green dashboard. 

 So we set up an experiment. We took a sample bookshelf app, let an AI coding agent generate its end-to-end tests, and then broke the app on purpose in three realistic ways. Every generated test stayed green. 

 “A failing test is annoying. A passing test that should have failed is worse because no one is expecting it.” 

 Then we described the same three user journeys in plain English to Kane CLI , the terminal testing agent from TestMu AI (formerly LambdaTest), and ran them against the same broken builds. All three failed, and each failure said what a real user would have run into. 

 Here’s how each bug got past the generated tests , how the plain-English check caught it, and the rule we now use to tell a test that verifies from a test that lies. 

 The rule: Assert the outcome, not the evidence of it 

 A test verifies when its assertion would fail if the user’s goal failed. A test lies when its assertion stays true after the feature breaks. 

 The difference is usually one step. “The book link is visible” versus “the book link opens the book.” “The URL contains the search term” versus “the results match the search term.” “The counter says 1” versus “the book is on my reading list.” 

 “A test verifies when its assertion would fail if the user’s goal failed. A test lies when its assertion stays true after the feature breaks.” 

 AI-generated tests drift toward the first kind for a simple reason: they’re written by reading the implementation. The agent sees an anchor tag, a heading, or a counter, and asserts on what it sees. Those details are easy to observe and easy to assert. They’re also the details that keep rendering after the real behavior breaks. 

 That’s why we wanted a second check that never reads the implementation. Kane CLI takes an objective written as a sentence, drives a real Chrome browser like a user would, and returns pass or fail against the outcome you described. There are no selectors, so it has nothing to inherit from the code the agent reads. It also separates the two jobs: the agent’s reasoning decides how to get through the flow, and a separate verification step decides the verdict. 

 The setup 

 The app under test is a small bookshelf built with Flask and Jinja templates. It lists books with titles, authors, ratings, and availability. Users can search, open a book, filter and sort the list, and save books to a reading list. 

 The app relied entirely on AI-generated tests. They looked reasonable, and they passed. To see how much they actually protected, we used mutations: small, deliberate changes that simulate a realistic regression. If a test still passes after a mutation, the mutant “survives,” and the test has a blind spot. 

 “AI-generated tests drift toward the first kind for a simple reason: they’re written by reading the implementation. They’re also the details that keep rendering after the real behavior breaks.” 

 Kane CLI needs Node.js 18 or higher and Chrome. Installing and signing in took two commands: 

npm install -g @testmuai/kane-cli
kane-cli login

 Homebrew users on macOS or Linux can run brew install LambdaTest/kane/kane-cli instead. 

 Case 1: A visible link is not a working link 

 What the generated test checked 

 The first generated test was meant to confirm that the home page shows books a user can open. It located the first book card’s link and asserted that it existed and was visible. 

 That proves a card is in the DOM. It says nothing about what happens when someone clicks it. 

 The bug we planted 

 We removed the href attribute from the book cards in the template. The cards still render, the titles still show, and nothing responds to a click. 

 After mutation, that block became: 

 Why the generated test lied 

 The test only asked whether the anchor tag existed and was visible. Both stayed true, so the mutant survived. 

 The plain-English check 

 We wrote the user’s goal as one sentence and ran it: 

kane-cli run 'Note the title of the first book on the home page, click it, and verify the page that opens shows that same title' --url http://localhost:5000

 To pass, Kane CLI has to click the card and land on a page showing the book it clicked. A link with no destination goes nowhere, so the objective can’t be met. 

 The coded fix 

 If you keep a coded test for this, it has to check where the link points, not just that it’s there: 

 This additional assertion verifies the link’s actual destination. When the mutation changes that destination, the test fails, and the mutant is killed. 

 Notice that even the hardened test checks an attribute, not the navigation. A JavaScript handler that swallows the click would still pass it. The plain-English check asserts the navigation itself. 

 Case 2: A search that returns results is not a search that works 

 What the generated test checked 

 The second generated test covered search. It typed a term, submitted the form, checked that the URL contained the query, checked that the heading reflected the term, and checked that some books came back. 

 It looks thorough. None of those assertions confirm that the returned books match the search. 

 The bug we planted 

 We removed the server-side filtering logic. The app still reads the query, still puts it in the URL, and still prints “Results for clean.” It just returns every book. 

 After the mutation, the application still receives the search query and displays it in the URL and result headings. But the filtering logic no longer runs and returns the full list of books even when a user searches for a specific title: 

 Why the generated test lied 

 After searching for “clean,” the test confirmed the browser was at ?q=clean, confirmed the heading, and asserted that the list of titles wasn’t empty. With filtering removed, the page still had titles, so every assertion held. 

 The plain-English check 

kane-cli run 'Search for clean and verify every book in the results has clean in its title' --url http://localhost:5000

 This objective names the outcome a searcher cares about. On the mutated build, the results include books with no “clean” in the title, so the check fails on the first one it reads. 

 The coded fix 

 The hardened coded test asserts that every returned title matches the query, not that the list has something in it. 

 The mutant is killed because the test explicitly asserts the search result, but the application returns books that don’t match the query. 

 Case 3: A correct counter is not a saved book 

 What the generated test checked 

 The third generated test covered the reading list. It clicked save on a book card, checked that the reading list counter went up, opened the reading list page, checked for the confirmation text, and checked the saved-book count. 

 The bug we planted 

 This time we left the template alone and broke the backend. We removed books=books from the render_template call, so the reading list page never receives the books. 

 Why the generated test lied 

 The counter is calculated separately and passed to the template as count, so it stays correct. Jinja doesn’t raise an error on a missing variable either. The {% if books %} check simply evaluates as false, and the page renders its empty state, with the counter and success text still in place. The test never asserted that the saved book itself appeared. 

 The plain-English check 

kane-cli run 'Save the first book on the home page to the reading list, open the reading list, and verify that same book title is listed there' --url http://localhost:5000

 A user who saves a book expects to find it on the list. On the mutated build, the list is empty, so the objective fails no matter what the counter says. 

 The coded fix 

 The hardened coded test adds the missing assertion: at least one book card is on the reading list, and its title matches the one that was saved. 

 This test fails since the mutation doesn’t satisfy the assertions that at least one book card and the expected saved book title are present in the reading list UI. 

 Spot the false passes in your own AI-generated tests 

 1. Ask what the assertion actually proves 

 We questioned the first AI-generated test case because, while it confirmed the book cards appeared in the UI, it didn’t actually tell us whether they were functional. Beyond checking whether an assertion passes, ask what could still be broken while it does.  

 2. Look for indirect signals instead of the actual outcome 

 Don’t rely on success messages, counters, URLs, or headings alone. Verify the result the user actually expects. If you’d rather author these outcome-first checks without writing code, KaneAI builds them in plain English from your tickets and specs. 

 3. Watch for assertions that can pass with empty or meaningless values 

 An application that returns data and processes a request doesn’t always behave as expected. A good example here is the second test case, where the AI-generated test still passed even when the search returned undesirable results. 

 4. Check whether the test verifies the expected data, not just its shape 

 A test that only verifies the shape of an expected value, such as the count, needs further scrutiny unless that’s its main purpose. In the third case, for instance, the test aimed to verify whether the home page loads usable books. However, it stopped at verifying the number of items and visibility, which qualified it for mutation.  

 “False passes occur when generated tests assert implementation details such as DOM presence, counts, URLs, and headings, so they keep passing even after the user-facing outcome breaks.” 

 False passes occur when generated tests assert implementation details such as DOM presence, counts, URLs, and headings, so they keep passing even after the user-facing outcome breaks. 

 5. Use mutation testing to challenge suspicious tests 

 As we’ve done, run your test cases against mutations that simulate real-life regressions. If your test still passes these mutations, your test suite is worth a closer look. 
 The post AI-generated tests: When they verify and when they lie appeared first on The New Stack .
