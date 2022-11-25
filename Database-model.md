## Tables
**rooms** - Basic information about certain room such as: id, number, floor, type id, max capacity, key owner id, opening and closing time, unavailability dates

**room_types** - Room types, placing it in separate table allows us to add new room types easily

**reservations** - Basic information about certain reservation such as: id, room_id, start_time, end_time, user_id

**users** - Basic information about certain user such as: id, email, password, name, surname, role id, ban end date

**roles** - roles, placing it in separate table allows us to add new roles easily

## Model
![DatabaseModelImage](https://cdn.discordapp.com/attachments/268446810861731841/1045723353576652900/MySQL_demo_physical_data_model-2022-11-25_16-31.png)