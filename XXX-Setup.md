Setup Sample Script



    # With Guard 0.8.0+ this will find the first defined 'less' guard:
    Guard.guards('less').run_all

    # If you're stuck on an older version for some reason, you can find manually:
    # less = Guard.guards.select { |g| g.is_a? Guard::Less }.first
    # less.run_all

