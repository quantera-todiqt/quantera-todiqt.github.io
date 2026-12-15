---
layout: default
title: ToDiQT Seminars
---

<section class="wrapper style1 fade-up">
<div class="inner">
<h2>ToDiQT Seminars</h2>
<p>An online series of invited talks organised by the QuantERA project ToDiQT. Talks are held on Zoom and are open to everyone. Click a talk for the abstract and joining details.</p>

<style>
.event-item {
  display: flex;
  gap: 1.5rem;
  padding: 1.5rem 0;
  border-bottom: 1px solid rgba(255,255,255,.1);
}
.event-item:last-child { border-bottom: none; }
.event-date-block {
  flex-shrink: 0;
  min-width: 68px;
  text-align: center;
  background: rgba(100,200,255,.15);
  border: 1px solid rgba(100,200,255,.3);
  border-radius: 6px;
  padding: .6rem .4rem;
  align-self: flex-start;
}
.event-month { font-size: .65rem; text-transform: uppercase; letter-spacing: .06em; opacity: .8; }
.event-day   { font-size: 1.8rem; font-weight: 700; line-height: 1; }
.event-year  { font-size: .65rem; opacity: .7; }
.event-info h3 { margin: 0 0 .3rem; }
.event-location { font-size: .85rem; opacity: .7; margin-bottom: .4rem; }
.event-past .event-date-block { background: rgba(255,255,255,.06); border-color: rgba(255,255,255,.15); }
@media (max-width: 540px) { .event-item { flex-direction: column; gap: .6rem; } }
</style>

{% assign talks = site.seminars | sort: "date" %}
{% assign today = site.time | date: "%Y%m%d" | plus: 0 %}
{% assign upcoming = "" | split: "" %}
{% assign past = "" | split: "" %}
{% for t in talks %}
  {% assign tday = t.date | date: "%Y%m%d" | plus: 0 %}
  {% if tday >= today %}{% assign upcoming = upcoming | push: t %}{% else %}{% assign past = past | push: t %}{% endif %}
{% endfor %}

<h3>Upcoming talks</h3>
{% if upcoming.size == 0 %}
<p><em>The next talk will be announced soon.</em></p>
{% endif %}
{% for talk in upcoming %}
<div class="event-item">
  <div class="event-date-block">
    <div class="event-month">{{ talk.date | date: "%b" }}</div>
    <div class="event-day">{{ talk.date | date: "%-d" }}</div>
    <div class="event-year">{{ talk.date | date: "%Y" }}</div>
  </div>
  <div class="event-info">
    <h3><a href="{{ talk.url }}">{{ talk.title }}</a></h3>
    <div class="event-location"><a href="{{ talk.url }}"><strong>{{ talk.speaker }}</strong></a>{% if talk.affiliation %} ({{ talk.affiliation }}){% endif %} &nbsp;|&nbsp; {{ talk.date | date: "%A, %B %-d, %Y" }}, {{ talk.start_time }}–{{ talk.end_time }} {{ talk.timezone }} &nbsp;|&nbsp; Online (Zoom)</div>
  </div>
</div>
{% endfor %}

{% if past.size > 0 %}
<h3 style="margin-top:2rem;">Past talks</h3>
{% assign past_rev = past | reverse %}
{% for talk in past_rev %}
<div class="event-item event-past">
  <div class="event-date-block">
    <div class="event-month">{{ talk.date | date: "%b" }}</div>
    <div class="event-day">{{ talk.date | date: "%-d" }}</div>
    <div class="event-year">{{ talk.date | date: "%Y" }}</div>
  </div>
  <div class="event-info">
    <h3><a href="{{ talk.url }}">{{ talk.title }}</a></h3>
    <div class="event-location"><a href="{{ talk.url }}"><strong>{{ talk.speaker }}</strong></a>{% if talk.affiliation %} ({{ talk.affiliation }}){% endif %} &nbsp;|&nbsp; {{ talk.date | date: "%B %-d, %Y" }}</div>
  </div>
</div>
{% endfor %}
{% endif %}

</div>
</section>
