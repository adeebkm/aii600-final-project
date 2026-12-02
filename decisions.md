# Decisions

This file is the history of the project. Append an entry when a choice changes the work: the quantity, the data, the split, the model, the loss, or the action. Leave old entries in place. A later entry can reverse an earlier one. If a result depends on a random draw, record the seed under Why. The split entry records the cutoff date, or the seed and the fraction. The pull request that merges the code names this entry.

All of the entries below were written on 28 November 2026, the day the project was built. The proposal and preliminary checkpoints were missed; nothing here is backdated.

## 2026-11-28: question, quantity and data

- Decision. Forecast the number of late cancellations per arrival date at one city hotel, to set how many rooms to oversell. Data: the public hotel booking demand dataset (Antonio, Almeida and Nunes 2019), city hotel only.
- Why. The decision is real, the loss is in euros, the room rates are in the data, and the file records when each cancellation happened, which is what separates a late cancellation from an early one.
- Alternative. Stocking bikes at a Capital Bikeshare station (set aside: a classmate has a bikeshare project with the same loss); approving loans on the German credit data (set aside: smaller, and the costs would be invented).
- Revisit. Access to a hotel's own data with capacity and occupancy would replace this file.
- AI. Claude Code proposed the topics, wrote the code and drafted this entry.

## 2026-11-28: decide 7 days before arrival

- Decision. The forecast covers bookings still active 7 days before arrival; a late cancellation is one inside those 7 days, or a no-show.
- Why. The loss assumes a cancelled room stays empty. That is closest to true in the final week. Most cancellations happen much earlier (see `fig/raw.png`), when the room can be resold.
- Alternative. Predict every cancellation from the day of booking, as most published analyses of this file do. Rejected: a room cancelled two months ahead is not lost, so the loss would be wrong.
- Revisit. Evidence on how quickly this hotel resells a cancelled room. The notebook's horizon table shows 3, 14 and 30 days for comparison.
- AI. Claude Code wrote the code and drafted this entry.

## 2026-11-28: the loss

- Decision. Cost per arrival date = r x (empty rooms) + w x (guests turned away), with r = 101 EUR (mean room rate in the training period) and w = 3r = 302 EUR. This gives alpha = r / (r + w) = 0.25.
- Why. An empty room loses one night's rate. A walked guest costs a room at another hotel, transport and goodwill; three times the rate is an assumption, not a measurement.
- Alternative. A symmetric loss (w = r), which would oversell the median. Rejected: it treats walking a guest as no worse than an empty room.
- Revisit. The hotel's actual cost of walking a guest. The notebook's sensitivity table covers 1 to 8 times the rate; at 8 times, the model saves almost nothing.
- AI. Claude Code wrote the code and drafted this entry.

## 2026-11-28: the split

- Decision. Train on arrival dates before 1 January 2017. Hold out 1 January to 31 August 2017 (243 dates, 14,087 bookings). Inside training, 1 September to 31 December 2016 is the validation period for choosing between models. Seed 600 for the neural network and the simulations.
- Why. The decision is about later dates, so the held-out set is a later period. A random split would let the model see the future level of a drifting rate.
- Alternative. A random 70/30 split of bookings. Rejected for the reason above.
- Revisit. More years of data would allow several rolling test periods.
- AI. Claude Code wrote the code and drafted this entry.

## 2026-11-28: features, and columns left out

- Decision. Use only fields fixed when the booking is made: lead time, room rate, nights, repeated guest, previous cancellations, previous stays, deposit type, market segment, customer type. Leave out assigned room, booking changes, special requests and country. Clip room rates to 0-400 EUR.
- Why. The source paper says some fields reflect the booking just before arrival. Using them 7 days out would leak the future. One room rate of 5,400 EUR is a data-entry error.
- Alternative. Use every column, as most tutorials on this file do. Rejected: leakage.
- Revisit. Timestamps on the changing fields would let them back in. Note the defect: "Non Refund" bookings cancel 99.8% of the time, so that column does not mean what its name says.
- AI. Claude Code wrote the code and drafted this entry.

## 2026-11-28: logistic regression, not a neural network or a level correction

- Decision. Logistic regression for each booking's chance of a late cancellation, fitted by minimising log loss.
- Why. On validation (122 dates) the costs per date were: no overselling 444 EUR, flat rate 375, logistic 356, neural network 338, logistic with a 90-day level correction 385. The network's edge was 18 EUR per date with a standard error of 8, about 5%. I kept the logistic model because its coefficients can be read and checked, and a 5% edge over four months is not established.
- Alternative. A neural network with one hidden layer of 16 units (rejected: small, uncertain gain, no readable weights). A trailing 90-day correction of the forecast level (rejected: it raised the validation cost).
- Revisit. The network keeping its edge on a second period. It did not: on the held-out dates it cost 255 EUR per date against 236 for the logistic model.
- AI. Claude Code wrote the code and drafted this entry.

## 2026-11-28: the spread of the count

- Decision. The count for a date is negative binomial with mean = the sum of the booking probabilities and variance = phi times the independent-booking variance, phi = 5.1 estimated by moments on the training dates.
- Why. The simulation check shows independent bookings give counts far too regular (standard deviation 3.6 against 6.0 in the data). Cancellations come in clumps.
- Alternative. Independent bookings (rejected by the simulation check and by calibration). A maximum-likelihood phi of 3.5, which fits ordinary dates better.
- Revisit. This choice matters. With phi = 3.5 the held-out cost is 270 EUR per date, barely below no overselling (275). The reported saving depends on the wider spread.
- AI. Claude Code wrote the code and drafted this entry.

## 2026-11-28: the action

- Decision. Recommend overselling the 25th-percentile forecast of late cancellations 7 days before each arrival date: about 1.6 rooms on an average date, none on dates with few bookings.
- Why. Held-out cost 236 EUR per date against 275 for no overselling and 280 for a flat rate: 39 EUR per date, about 14,400 EUR a year.
- Alternative. Do not oversell. It is the safe choice and the saving over it is modest.
- Revisit. The model predicted 1,208 late cancellations in the held-out period and 665 happened. If the rate keeps falling, or if the hotel is not full on most dates, the recommendation becomes "do not oversell". A guest was walked on 19% of held-out dates.
- AI. Claude Code wrote the code and drafted this entry.
