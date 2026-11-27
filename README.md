# =============================================================================
# BENNETT UNIVERSITY CLUB & SOCIETY DISCOVERY PLATFORM
# -----------------------------------------------------------------------------
# A console (text-menu) application that lets students:
#   - browse clubs by category
#   - search clubs by interest/skill keyword
#   - see upcoming events and which clubs are recruiting
#   - register for a club (saved to a CSV file)
#   - track their applications
#   - (organizers) add clubs / update events
#   - view a dashboard with ASCII bar charts
#
# The code is organised into 4 classes:
#   1. Club              - one club and its own small behaviours
#   2. Registration      - one student's application to a club
#   3. DiscoveryPlatform - the "brain": data loading/saving, searching, stats
#   4. PlatformUI        - everything the user sees: menus, input, printing
#
# Data is persisted in two CSV files:
#   clubs_data.csv     -> all clubs
#   registrations.csv  -> all student applications
# =============================================================================
#
# =============================================================================
# EXPERIENTIAL LEARNING (EL) ACTIVITIES 3-7 : WHERE EACH ONE IS IN THIS CODE
# =============================================================================
# Search this file for the tags [EL-3] [EL-4] [EL-5] [EL-6] [EL-7] to jump to
# the exact place where each activity is applied. 
#
# [EL-3] PROBLEM DECOMPOSITION
#    Big problem: students cannot easily discover, compare and join campus
#    clubs, and organizers cannot easily manage recruitment.
#    Sub-problem                  -> Module / main functions
#    1. Store and load data       -> DiscoveryPlatform: load_clubs, save_clubs,
#                                    load_registrations, append_registration
#    2. Find the right club       -> get_clubs_by_category, search_clubs,
#                                    get_open_clubs, Club.matches_interest
#    3. Register a student        -> register_flow, is_duplicate, next_reg_id,
#                                    register_student
#    4. Track applications        -> view_registrations, get_registrations_for
#    5. Organizer management      -> add_club_flow, update_club_flow, add_club,
#                                    update_club
#    6. Analyse the data          -> dashboard + statistics functions
#    7. Safe user input           -> ask_number, ask_text, ask_name,
#                                    ask_enrollment, clean_text
#
# [EL-4] CARD SORTING (organising information, inputs, processes, modules)
#    - Clubs sorted into 5 category 'cards'      -> self.categories
#    - User inputs sorted into 4 types           -> before ask_number
#    - Processes sorted into 8 menu options      -> show_menu / run
#    - Code sorted into 4 classes (data, record, logic, screen)
#    - Alternative approaches compared and justified at each '[EL-4]
#      ALTERNATIVE' comment (search method, sorting, fill rate, storage...).
#
# [EL-5] DECISION TREE DESIGN (nested conditions / control structures)
#    Look for '[EL-5]' tags. Best flowchart candidates:
#    (a) register_flow   (b) ask_number validation   (c) run (main menu)
#    (d) ask_enrollment  (e) interest_matcher        (f) dashboard section [4]
#
# [EL-6] OBJECT MODELING (entities, attributes, methods, relationships)
#    Entities: Club, Registration, DiscoveryPlatform, PlatformUI.
#    Encapsulation : each class keeps its data and the methods that use it.
#    Relationships : Platform HAS-MANY Club and Registration (composition);
#                    PlatformUI HAS-A Platform; Registration refers to a Club
#                    by its name (association).
#    Inheritance   : NOT used in this code (no class extends another). If your
#                    report needs it, present it as a possible future
#                    improvement, not as something implemented.
#
# [EL-7] DATA INTERPRETATION (summary tables, charts, patterns, insights)
#    Statistics functions in DiscoveryPlatform + the dashboard() screen:
#    summary table [1], category chart [2], top-5 chart [3], written
#    insights [4]. Look for the '[EL-7]' tags.
# =============================================================================


# [EL-6] OBJECT MODEL CARD 1 - Club
#    Attributes : club_id, name, category, interest_tags, description,
#                 upcoming_event, recruitment_status, current_members,
#                 max_capacity
#    Methods    : to_csv_row, has_seats, seats_left, is_open, can_accept,
#                 fill_percent, matches_interest
#    Relations  : many Club objects are stored in DiscoveryPlatform.clubs
# -----------------------------------------------------------------------------
# CLASS 1: Club
# Represents a single club/society. Stores its details and provides small
# helper methods (seat checks, search matching, CSV conversion).
# -----------------------------------------------------------------------------
