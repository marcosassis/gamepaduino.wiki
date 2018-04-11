[pt-br]

# comentário sobre a retrocompatibilidade nos controles da nintendo

sabia que os protocolos dos controles da nintendo, pelo menos dessa linha principal clássica, são super retrocompatíveis? (pelo menos até onde tenho conhecimento)

óbvio que a tecnologia muda e um monte de coisa aumenta ou muda junto. mas rolam umas coisas hehe algumas pessoas chamam de "coincidências" industriais. 

correspondência física dos botões

  //                                            0    1    2         3        4     5       6       7        8    9   10   11
  static const String SNES_gamepad::names[] = {"B", "Y", "select", "start", "up", "down", "left", "right", "A", "X", "L", "R"};


  static const String N64_gamepad::names[] = {
    // 0           1           2     3         4       5         6         7
      "A",        "B",        "Z",  "start",  "Dup",  "Ddown",  "Dleft",  "Dright",
    // 8           9           10    11        12      13        14        15
      "reset",    "unkown",   "L",  "R",      "Cup",  "Cdown",  "Cleft",  "Cright" };


#todo continue