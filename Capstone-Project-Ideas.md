### Ideas :
* Real Estate Sales
* Predicting Flight Delays
* Echo Cardiogram

### Details:

### Real Estate Sales  (Kaggle)

``Discover real estate market from looking at transaction records. Explore trends in the real estate market, and build a model to predict property sale value. ``

**Regression , >500 Instances of data, 16 attributes**

``BOROUGH                   Ordinal / Integer``

``NEIGHBORHOOD               Text``

``BUILDING CLASS CATEGORY      Text/ Multi-class``

``BLOCK                 Text``

``LOT                   Ordinal / Integer``

``ZIP CODE     Ordinal / Integer``

``RESIDENTIAL UNITS      Ordinal / Integer``

``COMMERCIAL UNITS      Ordinal / Integer``

``TOTAL UNITS          Ordinal / Integer``

``LAND SQUARE FEET       Ordinal / Integer``

``GROSS SQUARE FEET     Ordinal / Integer``

``YEAR BUILT          Ordinal / Integer``

``TAX CLASS AT TIME OF SALE      Text/ Multi-class``

``BUILDING CLASS AT TIME OF SALE      Text/ Multi-class``

``SALE DATE         Date/ Continuous``

``Class Variable:     SALE PRICE    Ordinal / Integer``


### Predicting Flight Delays   (Kaggle)
``Explore data for existence of relation between delays and Airline or Airports or weekdays. Also, to predict flight delays. ``

**Regression , >1000 Instances of data, 10 attributes**

``Airline       Text/ Multi class``

``Origin-Airport          Text/ Multi class``

``Destination-Airport      Text/ Multi class``

``Scheduled-Departure      Date/ Continuous``

``Actual-Departure   Date/ Continuous``

``Scheduled-Arrival       Date/ Continuous``

``Actual-Arrival    Date/ Continuous``

``Actual-Duration     Integer/ Ordinal   In min``

`Scheduled-Duration     Integer/ Ordinal     In min`

``Class Variable: Arrival-Delay      Integer/ Ordinal    In min``

### Echo Cardiogram   ``UCI Repository``

``Patient 1-year survival prediction``

``To statistically predict if a patient will survive beyond a year after having heart attack. The data used to make the inference is detailed below. Also, explore statistical relation between the independent variables. ``

**Classification , 132 Instances of data, 10 attributes**

``132 data instances will make a decent testing set to measure our primary class variable ie Survival-at-1 and also to explore relation of wall-motion-score and other independent variables.``

``Survival  ( sm )   Integer Ordinal         Months since heart attack the patient is alive``

``Still-alive  ( sa )     Binary Class Boolean         0 : dead or 1: alive``

``Age-at-heart-attack ( ah )    Integer ordinal``

``Pericardial-effusion ( pe )        Binary Class Boolean      1: no , 1: yes``

``fractional-shortening ( fs )       Real Ordinal     Low is abnormal``

``epps                    Integer Ordinal          High is abnormal``

``lvdd                     Real Ordinal             High is abnormal``

``wall-motion-score ( wms )            Real Ordinal                ``

``wall-motion-index ( wmi )            Real Ordinal``

`Class Variable:     Alive-at-1  ( a1)            Binary Class/ Boolean    0 : dead    1 : alive`