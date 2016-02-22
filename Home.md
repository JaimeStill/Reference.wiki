## Overview

![webframeworkdiagram](https://cloud.githubusercontent.com/assets/14102723/13229964/5dbce56e-d971-11e5-9330-54d40ed0786c.png)

This web framework breaks the web app into several logical segments:

> http:\\\domain.com\Controller\Action\Value

http:\\\domain.com | \Controller | \Action            | \Value 
------------------ | ----------- | ------------------ | ------------------
app root           | app domain  | app domain segment | optional access value

## app root
Consists of all app domains
Defined by:
* Angular Module
* Home Controllers
  * NOTE: Home represents the default app domain, similar to how Index.html or Default.html define the default page of a website
* Core libraries / services / components

## app domain
Consists of many segments that compose an app with a single point of focus
Defined by:
* The directives and services that compose the app domain
* A single MVC Controller and a single WebAPI Controller
* One or more MVC Views
  * Alternatively, each app domain could be a stand alone SPA

## app domain segment
A portion of the app domain that provides a singular function
Defined by:
* A controller Action method
* An MVC View
* A directive that composes and organizes the directives / services used for the segment
* The WebAPI routes used by services for that segment

## optional access value
A primitive passed into a segment Action method to determine the state of the segment. May or may not actually be required for an Action method.