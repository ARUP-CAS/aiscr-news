---
title: "TEST: Escapování <b>značek</b> & „uvozovek“"
excerpt: "Titulek, štítek i perex obsahují znaky <, >, & a uvozovky – musí se zobrazit jako text, ne jako HTML: <i>tohle není kurzíva</i>."
badge: "Test <b>"
---

Tělo obsahuje surové HTML, které se nesmí provést ani vykreslit:

<script>alert('test')</script>

<b>Tento text nemá být tučně.</b>

A v kódu: `<script>`.
