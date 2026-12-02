# Stockwise --- Fix Log

## a. Three fixes I accepted and why they matter to my users

**1. Separate physical, reserved, damaged and available stock.**

I accepted this because business owners need to know how much stock they
actually have and how much is available for sale. For example, at Relish
Oasis, if some cake boxes are damaged or already reserved for an order,
I shouldn't count them as available stock. Otherwise, I might end up
promising a customer something I don't have.

**2. Keep profit reporting, but show when some costs are missing.**

I accepted this because knowing how much profit a business is making is
important. However, I don't want Stockwise to show figures that are not
accurate. For example, if I record my cake sales but forget to include
the cost of some ingredients or packaging materials, Stockwise should
make it clear that some costs are missing instead of showing me an
incorrect profit figure. I want business owners to be able to trust the
information they see.

**3. Prevent duplicate transactions when users try again.**

I accepted this because some business owners may experience poor
internet connections while using Stockwise. For example, if I'm
recording a sale for Relish Oasis and the internet goes off, I might try
submitting it again because I'm not sure if the first attempt was
successful. Stockwise should be able to handle this without recording
the same sale twice, because that could affect my stock and financial
records.

## b. One suggestion I rejected or changed and why

**I changed the suggestion to add full offline support.**

The suggestion was to allow users to record sales even when they don't
have an internet connection. Although I understand why this would be
useful, I decided not to include full offline support in the MVP because
it could make the application more complicated, especially when updating
stock and handling sales.

Instead, I decided that Stockwise should work online for now but handle
internet interruptions properly. It should let users know when a
transaction has been saved successfully, show when something goes wrong
and prevent duplicate transactions if they try again.

## c. One assumption the AI made that I replaced with a real decision

The AI initially suggested that production could be removed from the MVP
to reduce the amount of work involved.

I decided to keep basic manual production in the MVP because I want
Stockwise to work for businesses like Relish Oasis, where I make
products before selling them. For example, I need to be able to record
when I produce cakes, brownies or cookies and update the quantity of
finished products available for sale.

However, I decided to keep production simple for the MVP. I won't
include recipes or automatic production costing for now. These can be
considered later when the costing rules are properly defined.
