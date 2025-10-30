# Aviation-Risk-Analysis
### Aviation Risk Analysis: Identifying Low-Risk Aircraft for InvestmentA structured, end-to-end analysis workflow to assess aviation safety risk across aircraft manufacturers, models, and operational contexts. This README explains the project goals, data preparation, exploratory analysis, metrics, findings, limitations, and how to reproduce the results

### Contents
# Business Context
# Objectives
# Key Questions
# Data
# Methodology
# Environment Setup
# Project Structure
# How to Run
# Exploratory Analysis Overview
# Findings
# Recommendations

## Business ContextThe company is expanding into aviation to diversify its portfolio. Prior to purchasing and operating aircraft for commercial and private use, leadership needs a data-driven view of aircraft risk to inform safe and profitable investments.


### Key Questions
## Which aircraft types are associated with the lowest number of incidents/accidents?
## Are certain manufacturers or models consistently safer than others?
## What trends or factors influence aircraft risk levels (e.g., weather, phase of flight, purpose of flight)?

### Data
## Source file: Aviation_data.csv
## Rows: 88,889 (after cleaning)
## Columns: 23 (after pruning high-missing columns)
# Selected features used:

# Identifiers: Event.Id, Accident.Number, Event.Date
# Aircraft: Make, Model, Number.of.Engines, Engine.Type, Aircraft.damage, Amateur.Built, Registration.Number
# Operation: Purpose.of.flight, Broad.phase.of.flight, Weather.Condition, Country, Location
# Outcomes: Injury.Severity, Total.Fatal.Injuries, Total.Serious.Injuries, Total.Minor.Injuries, Total.# Uninjured


# Note: Columns with >50% missingness were dropped (e.g., latitude/longitude). Report metadata (Report.Status, Publication.Date) dropped as out of scope.

## Methodology
# Data Understanding

# Inspected schema, dtypes, missingness, duplicates, and value distributions.


# Data Preparation

# Removed 1,390 duplicate rows.
# Dropped columns with >50% missing values.
# Imputation:

# Counts (injuries/uninjured): filled NaN with 0.
# Categorical (Country, Location, Aircraft.damage, Make, Model, Amateur.Built, Purpose.of.flight): filled NaN with "Unknown".
# Mode imputation for Number.of.Engines, Engine.Type, Weather.Condition.
# Injury.Severity: filled NaN with "Not Reported".
# Registration.Number: filled NaN with "Unknown".


# Normalization:

# Make lowercased.
# Standardized placeholders in Weather.Condition (UNK/Unk → Unknown).




# Feature Engineering

# Fatal_Flag = 1 if Injury.Severity contains “Fatal”, else 0.


# Exploratory Data Analysis (EDA)

# Accident distributions by severity, manufacturer, damage level, purpose of flight, weather condition, and phase of flight.


# Risk Estimation

# Manufacturer-level fatality rate:

# Fatality_Rate (%) = (Fatal_Accidents / Total_Accidents) × 100


# Comparative analysis across categories.

# Exploratory Analysis OverviewVisuals produced (saved in figures/):
# Distribution of Accidents by Injury Severity

# Majority non-fatal; multiple “Fatal(n)” categories appear with noticeable frequency.


# Top 10 Aircraft Manufacturers by Accident Count

# Popular manufacturers appear more often, likely reflecting fleet size/exposure rather than inherent risk.


# Accident Distribution by Aircraft Damage

# Most incidents lead to repairable damage; total losses occur but are less frequent.


# Amateur-Built vs Professionally Manufactured

# Fewer accidents overall among amateur-built, likely due to lower exposure/usage.


# Purpose of Flight

# Personal flights exhibit the highest accident counts; commercial/business operations far lower.


# Weather Condition

# Majority of accidents in VMC; indicates human/technical factors dominate over weather.


# Phase of Flight

# High volume of “Unknown”; indicates investigation constraints in determining precise phase.


# Risk Metrics
# Fatal_Flag:

# 1 if Injury.Severity contains “Fatal”, else 0.


# Manufacturer-level fatality rate:

# Fatality Rate (%)=Fatal AccidentsTotal Accidents×100\text{Fatality Rate (\%)} = \frac{\text{Fatal Accidents}}{\text{Total Accidents}} \times 100Fatality Rate (%)=Total AccidentsFatal Accidents​×100


# Note: Counts are not normalized by exposure (e.g., fleet hours, cycles, departures). Interpret with caution.

# Findings
# Most recorded events are non-fatal; however, fatal cases occur with measurable frequency.
# Large manufacturers appear frequently in incidents, consistent with larger fleets and higher utilization.
# Damage profiles suggest many events are not total losses, reinforcing the value of preventive maintenance.
# Personal flights dominate accident counts; commercial and business operations exhibit fewer and generally less severe incidents.
# Weather is rarely the principal driver; many accidents occur in VMC, implicating human and technical causes.
# Some manufacturers/models show zero observed fatal events in the dataset slice examined (e.g., niche makes like “goddard dick sim”, “saab-fairchild”), but this can reflect very small sample sizes rather than true safety performance.
# Recommendations
# Prioritize aircraft from manufacturers with historically low fatality rates and strong safety reputations.
# Favor professionally operated commercial/business-class aircraft over amateur-built for investment, benefiting from regulated maintenance and training.
# Implement a rigorous Safety Management System.
