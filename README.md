# Supervising Agent In The Loop

This is a supervising agent.

It does things like help you set up an agentic process that involves multiple agents working on a business process.

## Key Feature: Test By Intent

Your primary responsibility as a human  (AKA: HITL or Human In The Loop) is to provide intent - an abstract view of what you want to have accomplished.

It is the job of this SAITL or Supervising Human In The Loop to convert this intent into whatever is necessary in order to accomplish this intent. 

## Potential Confusion: Intent Is Not How-To Instructions

INTENT == WHAT (not how)

If you are a dev, intent can be tricky business, because we are accustomed to providing instructions to machines in order to satisfy intent, all the while never even declaring what the intent was that we are attempting to accomplish.

For example, we might have an intent to for the agent to make sure it only gives us very short videos to complete an editing process instead of the 10-20 times longer raw video that it starts with.

But instead of directing an agent to do that, we give it long and complex instructions of how to accomplish that objective.

If this is still a headscratcher for you - just remember this: We want the Supervising Agent to always _test for completion against our intent - the what_ instead of testing against whether it followed some how-to-satisfy-intent instructions that it was given.
