# Proposal

## Hypothesis

A logistic regression on what the hotel knows when a booking is made can forecast how many bookings will cancel in the last week before arrival well enough that overselling by a low quantile of that forecast costs less than not overselling at all.

The quantity is **the number of bookings for one arrival date that are still on the books 7 days before that date and then cancel or do not show up**. Units: bookings per arrival date. Time window: the final 7 days before arrival.

## Data

- **Source.** Antonio, Almeida and Nunes (2019), "Hotel booking demand datasets", *Data in Brief* 22, 41-49: bookings extracted by the authors from the property management systems of two hotels in Portugal. This project uses the city hotel only. The file is the combined copy published by TidyTuesday on 11 February 2020.
- **Unit of observation.** One booking. 79,330 city-hotel bookings; 40,465 of them are still active 7 days before arrival.
- **Time span.** Arrival dates 1 July 2015 to 31 August 2017 (788 arrival dates).
- **How it was collected.** A database extract of every booking due to arrive in that period, with its final status and the date the status was set.
- **How the measurement differs from what the decision needs.** The file records cancelled bookings. The decision needs empty rooms that could have been sold. The hotel's capacity and turned-away demand are not in the file, so the loss assumes every late cancellation leaves a sellable room empty. That overstates the gain on dates the hotel would not have filled: bias, not noise.
- **Republishing.** The source article is open access under CC BY 4.0, so the file is on this repository's `data` release.

## Decision affected by the model

The hotel's revenue manager decides, 7 days before each arrival date, how many rooms to sell beyond capacity. With the model she oversells the 25th-percentile forecast of late cancellations for that date; without it she either does not oversell or uses one flat cancellation rate for every booking.

Turning away a guest who holds a booking costs more than an empty room: the hotel pays for a room elsewhere, transport and goodwill. The loss sets that cost at three times the room rate.
