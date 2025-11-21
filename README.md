# add-total-votes
  issueToVote.totalVotes += voteWeight;

  if (issueToVote.totalVotes >= issueToVote.quorum) {
            issueToVote.closed = true;
    }
