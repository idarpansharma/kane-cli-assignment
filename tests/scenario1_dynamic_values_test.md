---
mode: testing
url: https://kaneai-playground.lambdatest.io
max_steps: 40
tags: [scenario1, dynamic-values, playground]
---

# Scenario 1: Drive a Flow with Dynamic Values

## 1. Open the Playground and Verify URL, Title, and Visual State
Go to https://kaneai-playground.lambdatest.io and wait for the page to load completely.
Verify the URL contains "kaneai-playground.lambdatest.io".
Verify the page title contains "KaneAI" and contains "Getting Started".
Verify the heading containing "Automate a Flow using Natural language" and the "Enable Notification" card are visible.

## 2. Complete All Five Steps of the Guided Walkthrough
On the "Enable Notification" card, click the toggle switch to turn notifications On, then verify the "Choose Environment" list is visible.
Click "Safari" in the "Choose Environment" list, then verify the "Mobile App" tab is visible.
Click the "Mobile App" tab, then verify the "Fill Form" section is visible and the placeholder of the Email input is "Enter email here".
Enter "{{smart.random_email}}" into the Email input field, enter "{{smart.random_string_8}}" into the Password input field, and click the "Submit" button.
Verify the completion screen is visible displaying the text "Click on save to execute your Test Steps.".

## 3. Capture a Runtime Value Without Hardcoding
Store the main completion message displayed on the screen as 'completion_message'.
Verify the completion message containing "automated your first test with KaneAI" is visible on the screen.

## 4. Reuse Stored Runtime Value in a Later Step and Validate It
Navigate to https://kaneai-playground.lambdatest.io, click the toggle switch on the "Enable Notification" card, click "Safari", and click the "Mobile App" tab to reach the "Fill Form" step.
Type the stored completion_message value into the Email input field and type "{{smart.random_string_8}}" into the Password input field.
Verify the Email input field value equals the stored completion_message value, then click the "Submit" button and verify the main completion message displayed on the screen matches the stored completion_message value.

## 5. Mix Assertion Methods Across URL, Title, Visual, and Console
Verify the URL contains "kaneai-playground.lambdatest.io".
Verify the page title contains "KaneAI" and contains "Getting Started".
Verify the completion message containing "automated your first test with KaneAI" and the footer text "Do alot more with KaneAI" are visible.
Verify there are no console errors on the page.
