### SR DB Interface
#RESTful API
1. Member
  * /api/members [POST]　　　　　　　　　　　　　　　　　　Create(**id**, **password**, sns)
  * /api/members [GET]　　　　　　　　　　　　　　　　　　　Read(all members)
  * /api/members/:member_id [GET]　　　　　　　　　　　　　　Read(selected member)
  * /api/members/:member_id/exercise/activate [GET]　　　　　　Activate exercise mode
  * /api/members/:member_id/exercise/deactivate [GET]　　　　　Deactivate exercise mode
  * /api/members/:member_id/update [POST]　　　　　　　　　Update(sns, end_device_id)
  * /api/members/:member_id/geofence [POST]　　　　　　　　Update(**start_latitude**, **start_longitude**, **end_latitude**, **end_longitude**)
  * /api/members/:member_id/token [POST]　　　　　　　　　　Update(**Firebase notification token**)
  * /api/members/:member_id [DELETE]　　　　　　　　　　　　Delete

2. End_device
  * /api/end_devices [POST]　　　　　　　　　　　　　　　　Create, Update
  * /api/end_devices [GET]　　　　　　　　　　　　　　　　　Read(all end_devices)
  * /api/end_devices/:end_device_id [GET]　　　　　　　　　　Read(selected end_device’s valid current infomation)
  * /api/end_devices/:end_device_id/list [GET]　　　　　　　　Read(selected end_device’s valid information list)
  * /api/end_devices/:end_device_id/list/:tracking_count [GET]　Read(selected end_device’s valid information list that has same tracking_count)
  * /api/end_devices/:time_stamp [DELETE]　　　　　　　　　　Delete(Before time_stamp)
