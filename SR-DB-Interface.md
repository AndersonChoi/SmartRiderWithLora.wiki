### SR DB Interface
#RESTful API
1. Member
  * /api/members [POST]　　　　　　　　　　　　　　　Create("id,password",sns)
  * /api/members [GET]　　　　　　　　　　　　　　　　Read(Get all members)
  * /api/members/:member_id [GET]　　　　　　　　　　Read(Get single member)
  * /api/members/:member_id/update [POST]　　　　　　Update(sns,end_device_id)
  * /api/members/:member_id/geofence [POST]　　　　　Update(start_latitude,start_longitude,end_latitude,end_longitude)
  * /api/members/:member_id [DELETE]　　　　　　　　Delete

2. End_device
  * /api/end_devices [POST]　　　　　　　　　　　　　　Create
  * /api/end_devices [GET]　　　　　　　　　　　　　　Read(Get all end_devices)
  * /api/end_devices/:end_device_id [GET]　　　　　　　Read(Get selected end_devices)
  * /api/end_devices/:time_stamp　　　　　　　　　　　Delete(Before time_stamp)