# How "Propose a spot" should work?

## Problem

We need a spot moderation.

## User flow

1. User submits a form with proposed change/new spot.
1. Proposal is reviewed by "modarators" and either accepted or rejected (possible with edits).
1. Once accepted spot is created/updated

## Authorization

- Only logged users can propose/edit spots
- Only "moderator" role can accept/reject proposals

## Idea A: spot_proposals table

We will mirror `spots` table to `spot_proposals` table.


