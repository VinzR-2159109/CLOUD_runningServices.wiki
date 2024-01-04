Running History SOAP Service Documentation

# 1. Service Overview<a name="service-overview"></a>
The RunningHistoryService is a SOAP service that allows users to manage and retrieve running activity records. It includes methods to calculate average pace, add running activities, and retrieve various statistics about the user's running history.

# 2. Service Implementation<a name="service-implementation"></a>
## 2.1 CalculateAveragePace<a name="calculateaveragepace"></a>
```cs
[OperationContract]
double CalculateAveragePace(string userId);
```

This method calculates and returns the average pace of the user's running activities.

## 2.2 AddRunningActivity<a name="addrunningactivity"></a>
```cs
[OperationContract]
void AddRunningActivity(string userId, double distanceInKm, double timeInMinutes);
```
This method allows users to add a new running activity to their history, providing distance in kilometers and time in minutes.

## 2.3 GetAllDistances<a name="getalldistances"></a>
```cs
[OperationContract]
List<double> GetAllDistances(string userId);
```
Retrieves a list of all distances for the user's running activities.

## 2.4 GetAllDurations<a name="getalldurations"></a>
```cs
[OperationContract]
List<double> GetAllDurations(string userId);
```cs
Retrieves a list of all durations for the user's running activities.

## 2.5 GetAllPaces<a name="getallpaces"></a>
```cs
[OperationContract]
List<double> GetAllPaces(string userId);
```
Retrieves a list of all paces for the user's running activities.

## 2.6 GetAllCaloriesBurned<a name="getallcaloriesburned"></a>
```cs
[OperationContract]
List<int> GetAllCaloriesBurned(string userId);
```
Retrieves a list of all calories burned for the user's running activities.

# # 3. RunActivity Class<a name="runactivity-class"></a>
```cs
namespace runningRecords.Models`
{
    public class RunActivity
    {
        public double DistanceInKm { get; set; }
        public double Duration { get; set; }
        public double Pace { get; set; }
        public int CaloriesBurned { get; set; }
    }
}
```
This class represents a running activity with properties for distance, duration, pace, and calories burned.

# 4. Service Hosting<a name="service-hosting"></a>
The SOAP service is hosted in a .NET application using the SoapCore library. The service is available at the endpoint /Service.asmx. The service uses the IRunningHistoryService interface for contract definition.
```cs
app.UseSoapEndpoint<IRunningHistoryService>("/Service.asmx", new SoapEncoderOptions());
```

# 5. Docker Configuration
The Docker configuration is included in the project to facilitate deployment. The service is exposed on port 5252.
To build the docker container use: 
`docker build . -t (fileName)`

