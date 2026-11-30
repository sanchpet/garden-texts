---
type: evergreen
aliases:
  - Time as an engineering system
domain: engineering
cover: "[[vremya-kak-inzhenernaya-sistema-20261130162012.png]]"
published: 2026-11-30
revised: 2026-11-30
revision: 1
translation: machine
---

> «Time, Dr. Freeman? Is it really that time again?» 
> 
> — G-Man, Half-Life 2

Time is one of the foundational concepts of human culture. Not a day of ordinary life passes without us actively using it; after all, in some terms a day is itself just one of the measures of time.

Time can be examined and modelled from different points of view. Most often it is treated as a resource and compared with, or set against, money ("Time is money"[^1] or "Time is worth more than money"). In this article I want to explain timekeeping as an engineering system: to work out how timekeeping is built and how it is applied to practical problems.

As we will see, measuring time is a harder problem than it might seem at first glance, especially given that for modern global systems to work, judgements about time have to be synchronised everywhere people live and do their work.

## Perceiving time
Before moving on to measuring time, I think it is important to discuss how we perceive it. If you think about it, you quickly conclude that perceiving time in seconds, minutes and even hours is not natural for a human at all. We perceive time through periodic natural phenomena we can observe, and historically we tied time to sunrises and sunsets by counting days, that is, to the movement of the Sun relative to the observer.

Fine-grained timekeeping is available to us because we can register oscillatory processes with periods far shorter than a second (more on that below). Counting days is available through observing celestial bodies. Observational measurement of time sits at the opposite poles of perception (micro and macro), while in everyday affairs there is usually nothing to hold on to. That is what makes precise timekeeping an important and difficult engineering problem.

It is also important to keep in mind that humans perceive time discretely. "Let's meet at 16:30," we tell a friend, implying that somewhere in the universe there is a moment, a click, after which 16:29:59 turns into 16:30:00. But time is a continuous quantity, and in reality there is no moment that could exactly separate those two seconds.

## Clocks
To stay focused on the subject, let us fix that physical clocks measure time in seconds. I call them physical because these clocks are meant to measure time in its physical sense[^2]. Physical clocks include digital and analogue ones.

The general principle of any clock is registering events in an *oscillating system*[^3]. The more stable the oscillations, the more stable the clock.
![[vremya-kak-inzhenernaya-sistema-20261130161623.jpg|Gnomon|right]]
To keep the story compact, this time I won't go into the history of analogue clocks. I'll only mention that the oldest instruments for measuring time are sundials in all their variety. Mechanical clocks based on the classic pendulum and the spring-driven balance also deserve a special mention.

Modern systems rely on digital clock technology, so I'll look at it in more detail.

### Digital clocks
#### Quartz clocks
A quartz clock uses a quartz crystal as its oscillating system.
![[vremya-kak-inzhenernaya-sistema-20261130123642.jpg|Quartz resonator|right]]
- The quartz crystal is laser-trimmed so that it mechanically resonates at a specific frequency (in a quartz resonator it looks like a small plate);
- *The piezoelectric effect*[^4]: mechanical force produces an electric field;
- An oscillator circuit produces a signal at the resonator's frequency;
- The cycles are then counted to obtain elapsed time.

> A small fact from [[50-garden/en/library/misbehaving|behavioural economics]] (marketing). In watch adverts the hands are often set to 10:10. First, so they don't cover the brand name. Second, that time on the dial reminds the buyer of a little smile (a smiley), which has a positive effect on loyalty.

##### Clock drift
Before going further, it is important to stop and unpack the notion of *drift*, which denotes the rate at which a clock's reading runs ahead of or behind true time:
- It is measured in **parts per million (ppm)**;
- One ppm equals one microsecond per second, which comes to 86 ms per day or 32 s per year;
- Most quartz clocks are accurate to within ±50 ppm. 

Quartz clocks are cheap to make, but they are not perfectly accurate. A good consumer quartz clock is accurate to ±15 seconds per month. The deviation comes from small manufacturing defects and from the fact that the crystal's oscillation frequency depends on temperature. Ordinary clocks are tuned to run accurately at room temperature.

#### Atomic clocks
When higher accuracy is needed, atomic clocks are used. They rely on the quantum-mechanical properties of certain atoms.
- The caesium-133 atom has a hyperfine transition at ~9 GHz;
- An electronic oscillator is tuned to this frequency;
- 1 second equals 9,192,631,770 periods of the radiation of the caesium-133 hyperfine transition. In the International System of Units (SI), the duration of the second is fixed precisely in this quantum-mechanical sense.
- Such a clock is accurate to one second in three million years.

Atomic clocks carry the idea of quartz clocks further. An atomic discriminator[^5] is added to the system to monitor changes in the signal of the quartz oscillator[^6].

##### GPS
Modern navigation stands on the shoulders of atomic clocks. GPS[^8] is a *satellite navigation system*. It works like this:
![[vremya-kak-inzhenernaya-sistema-20261130161445.jpg|A constellation of satellites around the Earth|right]]
- Several satellites (more than 30 in GPS) with atomic clocks on board orbit the Earth;
- They broadcast the current time and their position at very high resolution;
- GPS receivers compute the signal's propagation delay and from it the distance to each satellite, obtaining a highly precise location.

A GPS receiver can obtain time accurate to fractions of a microsecond[^7]. The receiver needs a fourth satellite to solve for the correction to its own imprecise quartz clock. This means that besides navigation, GPS can serve as a high-precision time source and synchronise less accurate clocks: a by-product of solving the navigation problem.

## What is one day?
### UTC
International Atomic Time (TAI, from the French Temps Atomique International)[^9] works well. However, as we discussed earlier, measuring time through the quantum-mechanical properties of atoms is detached from the everyday perception of time, which relies on watching sunsets and sunrises. One rotation of the Earth about its axis, unfortunately, does not take exactly 24 × 60 × 60 × 9,192,631,770 periods of caesium-133. Its duration can also change because of tides, earthquakes and melting glaciers. At some point we end up with two definitions of time: one based on quantum mechanics and the other based on astronomy. And these definitions don't agree.

To reconcile the two systems, UTC, Coordinated Universal Time, was created. It is based on TAI but includes adjustments for variations in the Earth's rotation[^12]. All the world's time is synchronised to UTC, and time zones are given as an offset from UTC in hours[^10].

### Leap second
Luckily for us, the Earth's rotation rate doesn't diverge very far from the measurements of the atomic clocks that drive UTC forward. To keep UTC within 0.9 seconds of astronomical time UT1[^12], the *leap second* mechanism was created[^11]. A very small "nudge" to keep UTC in sync with the Earth's rotation.

Every year, on 30 June and 31 December (the date is announced in advance), at 23:59:59 UTC one of three things happens:
- The clock jumps straight to 00:00:00, skipping a second. This is a negative leap second[^14];
- The clock moves to 00:00:00 after one second, as usual;
- The clock moves to 23:59:60 after one second, and only then to 00:00:00. This is a positive leap second.

As a common time standard, UTC acquired a significant drawback. On its scale a day can have 86,399 seconds, 86,400 seconds or 86,401 seconds. This causes problems. For example, to compute the time elapsed in seconds between two UTC dates, you have to consult the leap second table[^13]. Computing it for a date more than six months in the future is simply impossible, because there is not yet a way to calculate the Earth's rotation rate in advance.

## There is no single time in the world
Having read all of the above, you may begin to see that talking about time is **hard**. And you have to keep your finger on the pulse, because the standards change.

For example, on 15 October 2026 the General Conference on Weights and Measures (CGPM) adopted a resolution[^16]: from 20 May 2027, UTC will run without leap second adjustments[^15]. It turned out to be a real rush: the decision to abolish the leap second by 2035 was taken in 2022, but the date was brought forward because in recent years the Earth has started rotating faster, and the first negative leap second in history[^14] might have been needed. The reason for concern: support for it had never been tested in real systems!

The last positive leap second happened in 2016. Since then the difference between UTC and TAI has been -37 seconds. Because of UTC's uncertainties, many scientific fields use TAI. Most applied systems will keep using UTC. Software will no longer have to handle leap seconds, but that capability can't be removed from systems, so that historical timestamps are still parsed correctly.

World time is synchronous thanks to atomic clocks and GPS. Beyond that, the accuracy of time synchronisation depends on signal quality and on the number of intermediaries. Practically every clock in the world shows a time that differs at least a little. Different systems may handle leap seconds differently.

So to what extent can we rely on physical time in critical systems, especially distributed ones, where many events of different kinds can happen "simultaneously" in different parts of the planet and of the computer network? These problems have their own solutions, which will be covered in other articles.

![[vremya-kak-inzhenernaya-sistema-20261130162235.png]]
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: A phrase attributed to Benjamin Franklin.

[^2]: In the logical sense, time is treated as a sequence of events. It is an important model for many systems, but not the subject of this article.

[^3]: [Oscillation](https://en.wikipedia.org/wiki/Oscillation): an oscillating system is a physical system in which free oscillations can occur. — Wikipedia.

[^4]: [Piezoelectricity](https://en.wikipedia.org/wiki/Piezoelectricity): the mutual conversion of mechanical stress and electric voltage in certain crystals and ceramic materials. — Wikipedia.

[^5]: [Discriminator](https://en.wikipedia.org/wiki/Detector_(radio)): a device for monitoring changes in a signal. — Wikipedia.

[^6]: Not every atom is suitable as a discriminator. The atoms must be insensitive to various external influences. For example, rubidium oscillators cost tens of times less than caesium ones, whose price can reach tens of thousands of dollars. Rubidium drifts more, but it can be corrected by caesium clocks and GPS. If you can install an antenna, that is the cheaper and more practical solution, and it gives the required accuracy over short intervals without a GPS signal. Things didn't stop at caesium. More accurate clocks based on mercury and strontium atoms are being developed now. A new design of **nuclear** clock is also being studied, where the transitions are not of electrons but of isomers.

[^7]: A GPS receiver really needs a good signal. Data centres, for example, have too much electromagnetic interference, so the receiver is placed as a large antenna on the roof of the building. The signal also passes poorly through walls and floors (which is why your fitness watch asks for open space to get an accurate GPS signal).

[^8]: There are many operational satellite navigation systems. GPS belongs to the USA, but besides it there are Galileo (EU), GLONASS (Russia), BeiDou (China), IRNSS (India) and QZSS (Japan). I don't think the geopolitical and strategic importance of owning such a system needs explaining.

[^9]: TAI computes the precise time for the whole world as the average reading of hundreds of atomic clocks in laboratories around the world.

[^10]: It's funny that time on the Greenwich meridian, the reference time zone for UTC, originally had an astronomical meaning, since it was based on observations of the Sun's position from the observatory. Now this time is expressed in terms of atomic clocks.

[^11]: The leap second has a rather fascinating history. The English Wikipedia [article](https://en.wikipedia.org/wiki/Leap_second) gives a very detailed tour of the history of this mechanism.

[^12]: Astronomical time, based on measuring the Earth's rotation, is measured by the UT1 standard.

[^13]: And don't forget the Gregorian calendar rule: a year is 365 days, except leap years, per the rule `(year % 4 == 0 && (year % 100 != 0 || year % 400 == 0))`.

[^14]: A negative leap second has never happened in history.

[^15]: Now the difference between UT1 and UTC can reach 3600 seconds, that is, one hour. By estimates, UTC will as a result be continuous for at least several centuries. So instead of a leap second we got a leap hour, which is still thousands of years away. It won't be our problem, if we live that long at all.

[^16]: [Resolution 5 (2026) - BIPM](https://www.bipm.org/en/cgpm-2026/resolution-5)
