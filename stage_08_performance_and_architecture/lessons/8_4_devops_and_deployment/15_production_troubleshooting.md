# Production troubleshooting

Stay calm and restore the service first; find the full cause later.

Steps: confirm the effect, ask what changed recently, look at metrics and then logs, form one theory, and test it. Rolling back is often the quickest fix.

Check the usual suspects: disk full, memory, connections used up, expired certificate, a failing dependency. Afterwards write a short, blame-free review.
