starters = {
    "QB": [{"name": "Josh Allen", "projection": 24, "rank": 2, "season_avg": 25.3, "usage": 35.5}],
    "RB": [
        {"name": "Jahmyr Gibbs", "projection": 17.3, "rank": 15, "season_avg": 15, "usage": 17},
        {"name": "David Montgomery", "projection": 12.2, "rank": 31, "season_avg": 10.7, "usage": 13.5}
    ],
    "WR": [
        {"name": "Drake London", "projection": 16.9, "rank": 24, "season_avg": 13.5, "usage": 15},
        {"name": "Jakobi Meyers", "projection": 14.7, "rank": 16, "season_avg": 17.7, "usage": 10}
    ],
    "TE": [{"name": "Sam Laporta", "projection": 11.6, "rank": 7, "season_avg": 9.8, "usage": 6.5}],
    "FLEX": [{"name": "D.J Moore", "projection": 14.5, "rank": 48, "season_avg": 9.1, "usage": 5.5}]
}

bench = {
    "RB": [
        {"name": "Kenneth Walker", "projection": 13.0, "rank": 40, "season_avg": 12.1, "usage": 13.5},
        {"name": "Jordan Mason", "projection": 11, "rank": 29, "season_avg": 8.5, "usage": 16},
        {"name": "Trey Benson", "projection": 8.8, "rank": 29, "season_avg": 8.3, "usage": 7}
    ],
    "WR": [
        {"name": "Tet Mcmillan", "projection": 14, "rank": 33, "season_avg": 11.7, "usage": 7},
        {"name": "Rome Odunze", "projection": 14, "rank": 20, "season_avg": 23.8, "usage": 10}
    ],
    "QB": [{"name": "Caleb Wilson", "projection": 19, "rank": 11, "season_avg": 20.6, "usage": 32.5}],
    "TE": [{"name": "Brenton Strange", "projection": 7.9, "rank": 18, "season_avg": 7.3, "usage": 4.5}]
}

  
def player_score(player):
    return (0.4 * player["projection"] +
            0.3 * player["season_avg"] +
            0.2 * player["usage"] +
            0.1 * (40 - player["rank"]))

def optimal_lineup(starters, bench):
    # Combine all players
    all_players = {}
    for pos, players in starters.items():
        all_players[pos] = players[:]
    for pos, players in bench.items():
        if pos in all_players:
            all_players[pos].extend(players)
        else:
            all_players[pos] = players[:]

    final_lineup = {}
    used_players = []

    # Pick QB
    best_qb = None
    best_score = -1
    for qb in all_players.get('QB', []):
        score = player_score(qb)
        if score > best_score:
            best_qb = qb
            best_score = score
    if best_qb:
        final_lineup['QB'] = best_qb
        used_players.append(best_qb['name'])

    # Pick 2 RBs
    final_lineup['RB'] = []
    for _ in range(2):
        best_rb = None
        best_score = -1
        for rb in all_players.get('RB', []):
            if rb['name'] in used_players:
                continue
            score = player_score(rb)
            if score > best_score:
                best_rb = rb
                best_score = score
        if best_rb:
            final_lineup['RB'].append(best_rb)
            used_players.append(best_rb['name'])

    # Pick 2 WRs
    final_lineup['WR'] = []
    for _ in range(2):
        best_wr = None
        best_score = -1
        for wr in all_players.get('WR', []):
            if wr['name'] in used_players:
                continue
            score = player_score(wr)
            if score > best_score:
                best_wr = wr
                best_score = score
        if best_wr:
            final_lineup['WR'].append(best_wr)
            used_players.append(best_wr['name'])

    # Pick TE
    best_te = None
    best_score = -1
    for te in all_players.get('TE', []):
        if te['name'] in used_players:
            continue
        score = player_score(te)
        if score > best_score:
            best_te = te
            best_score = score
    if best_te:
        final_lineup['TE'] = best_te
        used_players.append(best_te['name'])

    # Pick FLEX (best remaining RB/WR/TE)
    best_flex = None
    best_score = -1
    for pos in ['RB', 'WR', 'TE']:
        for player in all_players.get(pos, []):
            if player['name'] in used_players:
                continue
            score = player_score(player)
            if score > best_score:
                best_flex = player
                best_score = score
    if best_flex:
        final_lineup['FLEX'] = best_flex

    return final_lineup

def bench_trade_advice(final_lineup, bench):
    advice = []
    used_names = []
    for pos, players in final_lineup.items():
        if isinstance(players, list):
            for p in players:
                used_names.append(p['name'])
        else:
            used_names.append(players['name'])

    for pos, b_players in bench.items():
        for b_player in b_players:
            if b_player['name'] in used_names:
                continue
            b_score = player_score(b_player)

            relevant_starters = []
            if pos in final_lineup:
                if isinstance(final_lineup[pos], list):
                    relevant_starters.extend(final_lineup[pos])
                else:
                    relevant_starters.append(final_lineup[pos])

            for s_player in relevant_starters:
                s_score = player_score(s_player)
                if b_score > s_score * 0.95:
                    advice.append(
                        "⚡ Bench player {} (score {:.2f}) is close to starter {} (score {:.2f}) — consider trading or using him.".format(
                            b_player['name'], b_score, s_player['name'], s_score
                        )
                    )
                    break
    return advice

# Example usage
final_lineup = optimal_lineup(starters, bench)
trade_advice = bench_trade_advice(final_lineup, bench)

# Display results
print("🏈 Optimal Lineup:")
for pos, players in final_lineup.items():
    if isinstance(players, list):
        for p in players:
            print("{} ({}): {:.2f}".format(p['name'], pos, player_score(p)))
    else:
        print("{} ({}): {:.2f}".format(players['name'], pos, player_score(players)))

print("\n🔄 Bench Trade Advice:")
for line in trade_advice:
    print(line)
