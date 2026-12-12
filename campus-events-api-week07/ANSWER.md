1. Why does Booking have eventId but Event has no bookingIds?
   
A column holds one value per row, so an event cannot store a list of booking ids. Instead each booking stores the one event it belongs to: the foreign key always lives on the "many" side of a 1-N relation (Booking.eventId). `bookings Booking[]` in Prisma creates no column; Prisma finds them with WHERE "eventId" = ?.

2. Why keep `booked` if we can compute it with SUM?
   
Reading one stored number is much cheaper than SUM over all bookings on every event list, and it gives one row we can check and update atomically to prevent overbooking. Because the value is duplicated, every write that changes bookings must also change `booked` in the same transaction: increment on create, decrement on delete.

3. prisma migrate dev vs prisma generate
   
`migrate dev` compares the schema with the migration history, writes a new SQL migration file and runs it on the database. `generate` only rebuilds the TypeScript client (types like Event, Booking) in src/generated. Only `migrate dev` changes the database.

4. 1 query vs 21 queries
   
This is the N+1 query problem: 1 query for the 20 events, then 1 query per event for its bookings. `include` loads the relation together with the events:
    prisma.event.findMany({ take: 20, include: { bookings: true } })
Prisma then fetches all bookings in a single WHERE "eventId" IN (...) query instead of 20 separate ones.

5. Two students book the last seat at the same moment

Read-check-update: A reads booked = 99, B reads booked = 99, both check 99 + 1 <= 100 in JavaScript and pass, both write. Two bookings are created for one seat, because the other request can run between the check and the write.
Conditional updateMany: UPDATE ... SET booked = booked + 1 WHERE id = 1 AND booked <= 99. PostgreSQL locks the row while updating. A updates first (count = 1). B waits for the lock, then re-checks the WHERE against the new value 100, which fails, so count = 0 and we return 409. The check and the write are one atomic statement.