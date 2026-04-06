# Barbering Business Revenue and Customer Trends Analysis

## Project Overview

This project analyses a structured barbering business dataset to identify key revenue drivers, customer behaviour patterns, and operational trends.

The aim is to demonstrate how data analysis can be used to support decision-making in a small service-based business.

---

## Objectives

The analysis focuses on the following questions:

- Which services generate the most revenue?
- Which days of the week are busiest?
- Do returning customers spend more than new customers?
- Which appointment times are most profitable?
- Which services are most efficient in terms of revenue per minute?

---

## Tools Used

- Python
- pandas
- matplotlib

---

## Dataset

The dataset represents a simulated barbering business with appointment-level data, including:

- Date and day of the week
- Service type
- Customer type (new or returning)
- Appointment time
- Price, tip, and total revenue
- Duration of each appointment

---

## Key Visualisations

### Total Revenue by Service Type
This chart shows which services contribute most to total revenue.

![Total Revenue by Service Type](images/revenue_by_service.png)

---

### Appointments by Day of the Week
This chart highlights which days are busiest in terms of appointment volume.

![Appointments by Day of Week](images/appointments_by_day.png)

---

### Average Spend by Customer Type
This chart compares the average spend of new and returning customers.

![Average Spend by Customer Type](images/average_spend_by_customer.png)

---

### Revenue by Appointment Time
This chart shows how total revenue varies across different times of the day.

![Revenue by Appointment Time](images/revenue_by_time.png)

---

### Revenue per Minute by Service Type
This chart shows which services are most efficient in terms of revenue generated per minute.

![Revenue per Minute by Service Type](images/efficiency_by_service.png)

---

### Average Tip by Service Type
This chart shows how tipping behaviour varies across different services.

![Average Tip by Service Type](images/tip_by_service.png)

---

## Key Findings

- Revenue was not evenly distributed across services, with certain services generating a larger share of total income.
- Appointment demand was higher on specific days of the week, indicating predictable peak periods.
- Returning customers showed a slightly higher average spend than new customers, suggesting the importance of customer retention.
- Revenue varied across different times of the day, highlighting more commercially valuable time slots.
- Some services were more time-efficient than others when considering revenue per minute, which could inform pricing or scheduling decisions.

---

## Conclusion

This project demonstrates how data analysis can be used to better understand business performance in a service-based setting.

By analysing revenue, customer behaviour, and service efficiency, it becomes possible to identify trends that could support decisions around pricing, scheduling, and customer retention.

---

## Future Improvements
- Incorporating real-world data instead of simulated data
- Adding more detailed time analysis, such as hourly trends
- Building an interactive dashboard using Power BI or Tableau
- Extending the analysis to include customer retention modelling

---

## Project Structure

```text
barbering-business-analysis/
├── README.md
├── Barbering_analysis.ipynb
├── data/
│   └── barber_data.csv
├── images/
│   ├── revenue_by_service.png
│   ├── appointments_by_day.png
│   ├── average_spend_by_customer.png
│   ├── revenue_by_time.png
│   ├── efficiency_by_service.png
│   └── tip_by_service.png




