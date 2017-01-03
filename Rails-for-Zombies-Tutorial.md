Answers to the [Rails for Zombies Tutorial](http://railsforzombies.org/).

## Level 1

### Find I

    z = Zombie.find(1)

### Create

    z = Zombie.create

### Find II

    z = Zombie.last()

### Query

    z = Zombie.order(:name)

### Update

    z = Zombie.find(3)
    z.update(graveyard: 'Benny Hills Memorial')

### Destroy

    Zombie.delete(3)

## Level 2

### Create model

    class Zombie < ActiveRecord::Base
    end

### Validations I

    class Zombie < ActiveRecord::Base
      validates :name, presence: true
    end

### Validations II

    class Zombie < ActiveRecord::Base
      validates :name, presence: true, uniqueness: true
    end

### Validations III

    class Zombie < ActiveRecord::Base
      validates :name, presence: true, uniqueness: true
    end

### Belongs to

    class Weapon < ActiveRecord::Base
      belongs_to :zombie
    end

### Relationship find

    w = Zombie.find(1).weapons
    w = Zombie.where(name: 'Ashley').first.weapons

## Level 3

### Views simple

    <h1><%= zombie.name %></h1>

    <p>
      <%= zombie.graveyard %>
    </p>

### Linking

    <p>
    <%= link_to zombie.name, zombie_path(zombie) %>
    </p>

### Each blocks

    <ul>
    <% zombies.each do |zombie| %>
      <%= zombie.name %>
    <% end %>
    </ul>

### If

    <ul>
      <% zombies.each do |zombie| %>
        <li>
          <%= zombie.name %>
          <% if zombie.tweets.size > 1 %>
            <em>SMART ZOMBIE</em>
          <% end %>
        </li>
      <% end %>
    </ul>

### Linking in blocks

    <ul>
      <% zombies.each do |zombie| %>
        <li>
          <%= link_to zombie.name, edit_zombie_path(zombie) %>
        </li>
      <% end %>
    </ul>

## Level 4

### Show action

    class ZombiesController < ApplicationController
      def show
        @zombie = Zombie.find(params[:id])
      end
    end

### Respond to

    class ZombiesController < ApplicationController
      def show
        @zombie = Zombie.find(params[:id])

        respond_to do |format|
          format.html
          format.xml { render xml: @zombie}
        end
      end
    end

### Controller create action

    class ZombiesController < ApplicationController
      def create
        @zombie = Zombie.create(zombie_params)
        redirect_to @zombie
      end

      private

      def zombie_params
        params.require(:zombie).permit(:name, :graveyard)
      end
    end

### Controller before action

    class ZombiesController < ApplicationController
      before_action :find_zombie
      before_action :has_tweets, only: :show

      def show
        render action: :show
      end

      def find_zombie
        @zombie = Zombie.find params[:id]
      end
  
      def has_tweets
        if @zombie.tweets.size == 0
          redirect_to zombies_path
        end
      end
  
    end

## Level 5

### Resource route

    TwitterForZombies::Application.routes.draw do
      resources :zombies
    end

### Route matching

    TwitterForZombies::Application.routes.draw do
      resources :zombies
      get '/undead' => 'zombies#undead'
    end

### Route redirecting

    TwitterForZombies::Application.routes.draw do
      resources :zombies
      get '/undead' => redirect('/zombies')
    end

### Root route

    TwitterForZombies::Application.routes.draw do
      resources :zombies
      root to: 'zombies#index'
    end

### Named route

    TwitterForZombies::Application.routes.draw do
      resources :zombies
      get '/zombies/:name', to: 'zombies#index', as: 'graveyard'
    end
