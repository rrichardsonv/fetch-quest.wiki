# [Fetch Quest*](https://play.google.com/store/apps/details?id=com.ionicframework.testrequest396495)
_*Link to google play store_
## Roles

As we learned more about the tech stack we were working with, the roles of the team became more defined. 

+ Dereck emerged as the one with the most Ionic 2 expertise and became the lead for the mobile client. He reviewed all design decisions for the app (should this be a provider or service?) and managed the flow of declarations, modules, and tabs. The main features he worked on were login, registration, and the quests tab.
 
 
+ Vadim  primarily paired with Dereck for the first half of the project as he was focused on learning more about Ionic 2. For the second half he worked full stack building the Avatar Page and the routes for Equips. Additionally he wrote many of the style sheets for the mobile client and integrated the majority of Ionic 2 components.


+ My responsibility first and foremost was as product manager; however, I was also the lead for the API, and responsible for all aspects of the Map tab. Additionally I spent a large chunk of my day helping the rest of my team debug their features and meeting with one of the other team's members. She was also reponsible for a geolocation feature on her teams project and we found taking time to  trade tricks and reviewing one another's work saved us both a lot of time.


+ Bob primarily paired with for the first half of the project and was focused on the backend and the visual and text content of the project. He built the structure of the api and token user auth. In the second half of the project he got the baton from Dereck and split his time between writing stylesheets with Vadim and finishing and refactoring login and registration.

## My Typical Day

A typical day consisted of a morning stand-up at 9am of reviewing pull requests and delegating features. Then I'd spend the rest of the morning coding solo (primarily on the Mobile Client). We'd do a stand up at lunch to check in and after lunch I would pair with Dereck to check in on the mobile client as a whole and have him review my feature. 

In the afternoon I would work on the Api either next to Bob or pairing with him. My afternoons were heavy on interruptions and I'd often spend more time helping my team debug their code than coding myself.

We'd do an end of day stand-up and break for dinner and then work together as a team one feature at a time in the mobile client in the evening. We'd cycle through pairing with one another, discussing, debugging and taking breaks to avoid burn-out.

At around 10pm we'd have one last stand-up to vent and reflect and then head out.

## Api

### Highlights
#### User Model
_Starting on line 40 of app/models/user.rb (editted for formatting)_

	def incompleted_errand_locations
    	self.errands.where(completed: 0).collect do |errand| 
          data = {
            lat: errand.lat, 
            lng: errand.lng, 
            hook: errand.quest.hook, 
            npc_thumb: errand.npc.avatar_url, 
            id: errand.id
            }
          data
        end
  	end

    def errands_and_quests
      self.errands.collect do |errand|
         quest = errand.quest
         npc = errand.npc
         data = {
          task: errand.task,
          completed: errand.completed,
          updated_at: errand.updated_at,
          quest_description: quest.description,
          npc_avatar_url: npc.avatar_url,
          npc_name: npc.name
        }
      end
    end
 
 I wrote both of these methods to move data formating and aggregation server side.  Originally we were passing all fields from associated Errands, Quests, and NPC's for each _GET /errands_. We ran into problems with overfilling mobile storage storing the data to avoid making calls and slowdown problems iterating through unneeded data when loading markers on the Map tab.

In retrospect I would refactor this logic to the Errands model with a custom association to call it for better organization (biggest indication that this was messy was looking for this in errand.rb then quest.rb before finally checking user.rb)

Note: I'm not a fan of the way ActiveRecord handles boolean values due to an annoying bug that was giving me 'f' instead of false on an earlier project so I used a binary integer instead with validations.

#### Testing
_Starting on line 18 of spec/controllers/sessions_controller_spec.rb (editted for formatting)_


    it "returns unauth without key" do
      unkeyed_user_data = {
      password: user_data[:password], 
      email: user_data[:email]
      }
      post :create, unkeyed_user_data
      expect(response).to have_http_status(:unauthorized)
    end

_Starting on line 46 of spec/controllers/sessions_controller_spec.rb (editted for formatting)_

    it "generates a new unique token on login" do
      keyed_user_data = {
      password: user_data[:password], 
      email: user_data[:email]
      }
      keyed_user_data[:key] = test_env.key

      post :create, keyed_user_data
      first_token = JSON.parse(response.body).fetch('token')

      post :create, keyed_user_data
      second_token = JSON.parse(response.body).fetch('token')


      expect(first_token).not_to eq(second_token)
    end

Testing kept moving down on the backlog due to the difficulty of learning Ionic 2 on the fly so at a certain point I just took 2 days just writing tests for the backend, refactoring, and adding print statements to make reading the server logs easier.  With the exception of equips and 1 or 2 tests in _errands_controller_spec.rb_ most of the tests came out of that time. These two tests in particular really vindicated me. They revealed a whole host of bugs around token and api key handling. Users could be created without an Api key (due to before action and filter mix-ups) and Token's would expire and never be reissued due to _regenerate_ being spelled _regenarate_ (which Travis CI revealed the day before our presentation)
****
## Mobile
### Summary

### Highlights
#### Map Tab
_Starting on line 9 of src/pages/map/map.html (editted for formatting)_


    <ion-content class="fq-page">
      <ng2-map class='long-map' [options]="mapOptions">
        <custom-marker 
        	  *ngFor="let pos of positions"
              [position]="pos">
           <div class="avatar walk-south">
           </div>
        </custom-marker>
        <marker 
        	*ngFor="let errand of errands"
            [icon]="errand.icon" 
            [position]="errand.coords"
            (click)="showInfoPane(errand)">
        </marker>
      </ng2-map>

The features I personally wrote on the mobile client were in or related to the Map tab. I knew I wanted a map that felt like an old gameboy rpg and after playing around with a variety of implementations (using both google map's api and mapbox's api)I ended up settling on the [ng2-map](https://github.com/ng2-ui/map) with a json object for styling so that I could focus on managing a variety of custom markers.

_src/pages/map/map.ts (editted for formatting)_

_line 124_

   	start(){
      this.positions = [];
      let myLat: number, myLng: number;
      this.locationTracker.startTracking();
      this.positions.push([
      this.locationTracker.lat, 
      this.locationTracker.lng
      ]);
      }

_line 171_

	for(var i = 0, j = data.data.length;i<j; i++){
  	localStorage.setItem("markers",JSON.stringify(self.errands));
          self.errands.push({
            errand_id: data.data[i].id,
            coords: [data.data[i].lat, data.data[i].lng],
            thumbnail: data.data[i].npc_thumb,
            hook: data.data[i].hook,
            icon: self.randomIcon()
          });
        }

We're getting the location of the markers via a request service that dereck built that makes api calls on Tab push. Storing that information inside markers not only to place the marker but so that  it presents a small popup frame with the npc and quest on interaction.

The players location (position) is coming from a provider that I wrote with the aid of an excellent tutorial on interacting with native geolocation.  

_Line 58 of /src/providers/location-tracker.ts (editted for formatting)_

	this.watch = Geolocation.watchPosition(options)
		.filter((p: any) => 
        	p.code === undefined)
            .subscribe((position: Geoposition) =>{
            console.log(position);
      		this.zone.run(() => {
        	console.log("CHECKING YOUR LOCATION");
        	this.lat = position.coords.latitude;
        	this.lng = position.coords.longitude;
        	this.storageService.replace([
				this.lat, 
				this.lng
		]);
      });

The most interesting aspect of which is this filter function on javascripts .watchPosition() which, due to the context that it is running in needs to be very careful with the errors that it is throwing. By filtering non-geolocation objects out of the watch and then subscribing to it as an observable you get functionality similar to native Background Geolocation that you can fall back on safely.






